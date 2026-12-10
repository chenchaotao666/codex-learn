# Codex 怎样保存一段会话，又怎样读回历史消息？

在本地 Codex 里，如果要找到“昨天这个线程里，用户问了什么、助手调用了哪个工具、工具返回了什么”，入口是 **`sessions/YYYY/MM/DD/rollout-*.jsonl`**。一个普通持久化线程有自己的 rollout，Codex 按顺序向其中追加结构化记录。会话列表通过线程元数据定位它；恢复推理时，Codex 从这些记录重建活动历史。另一个很像答案的文件 `history.jsonl` 只记录用户输入文本，适合回答“我以前输入过什么”。[生成 rollout 路径](../../codex-rs/rollout/src/recorder.rs#L1665) · [全局输入历史的结构](../../codex-rs/message-history/src/lib.rs#L62)

以下追踪仓库提交 `fa16aac805` 的本地持久化线程。示例里的消息和时间为教学构造；第 5 节另外给出仓库测试的原始数据和断言。

## 1. 一段聊天，磁盘上究竟存了什么？

假设你在本地 Codex 里开了一段聊天，给它起名「查配置」。你问「配置文件叫什么？」，Codex 回答「叫 config.toml。」。这里，**会话**就是整段「查配置」聊天；**消息**是里面的每一次发言。一段会话可以有很多条消息。

**问答正文主要存到一个文件里。** 默认在用户主目录的 `.codex/sessions/年/月/日/` 下，文件名以 `rollout-` 开头。普通新会话有自己的文件；在这段对话里继续问，后来的记录继续往这个文件末尾追加。格式叫 **JSONL**，意思是每行一个 JSON 对象。[生成文件路径](../../codex-rs/rollout/src/recorder.rs#L1665) · [逐行写入](../../codex-rs/rollout/src/recorder.rs#L2124)

只看与这次问答有关的字段，这个文件读起来是这样。实际记录还有时间、类型等字段，下一节给出完整的消息行示例。

| 同一个会话文件里的记录 | 这条记录装的是什么 |
| --- | --- |
| 会话开头 | 当前会话的 ID、创建时间、在哪个工作目录打开 |
| 你发的消息 | 说话人是用户，内容是「配置文件叫什么？」 |
| Codex 发的消息 | 说话人是助手，内容是「叫 config.toml。」 |

所以，即使找到了 `history.jsonl`，**想还原这两个人的问答，首先要读的仍然是上面的会话文件**。里面还可以有工具调用和结果等记录。[会话开头的字段](../../codex-rs/protocol/src/protocol.rs#L3622) · [文件允许写哪些记录](../../codex-rs/history/src/rollout_payload.rs#L51)

### 其余四个地方分别有什么用？

下面沿用同一段「查配置」聊天。SQLite 是一个数据库文件，里面有表，可以按某个字段查出需要的几行。下表列的是与本例有关的字段。

| 地方 | 会存成什么样 | 为什么单独存 |
| --- | --- | --- |
| **会话列表** · `state_5.sqlite` 的 `threads` 表 | **一段会话一行**。这一行有会话 ID、显示名称「查配置」、最后更新时间、正文文件路径 `rollout_path` 等。 | 打开侧边栏时，按更新时间查标题就能列出会话；点进「查配置」后，可以根据路径找到它的正文。[建表 SQL](../../codex-rs/state/migrations/0001_threads.sql#L1) · [查询列表](../../codex-rs/state/src/runtime/threads.rs#L443) |
| **分页显示的聊天内容** · `thread_history_1.sqlite` | 在分页历史模式下，`thread_turns` 表用一行记一轮交互的状态；`thread_items` 表用一行记一个可展示条目。条目有会话 ID、回合 ID、条目 ID、顺序和 `item_json`。本例中的问题和回答可以作为两个条目显示。 | 长对话向上翻页时，直接查询需要的那一页。**这里也有正文**：Codex 先写会话文件，再根据已写入的记录整理出这些数据库行。[两张表的结构](../../codex-rs/state/thread_history_migrations/0001_thread_history.sql#L1) · [从会话文件生成分页数据](../../codex-rs/thread-store/src/local/live_writer.rs#L562) |
| **终端输入框的历史** · `history.jsonl` | 开启输入历史时，你提交问题会追加一行，有 `session_id`、时间 `ts` 和 `text`。本例的 `text` 是「配置文件叫什么？」。 | 供终端输入框找回你以前输入过的话。助手回答「叫 config.toml。」保存在会话正文里。[三个字段](../../codex-rs/message-history/src/lib.rs#L62) · [终端提交输入时的写入位置](../../codex-rs/tui/src/app/thread_routing.rs#L713) |
| **会话名字的索引** · `session_index.jsonl` | 记录名字更新时追加一行，字段为 `id`、`thread_name`、`updated_at`。例如把「查配置」改名为「配置文件位置」，同一 ID 下就有一条较新的名字记录。 | 按名字或 ID 查找会话名称时，以较新记录为准。改名无需改写过去的每条聊天消息。[名字记录与追加逻辑](../../codex-rs/rollout/src/session_index.rs#L23) |

一个直接的核对办法是找「**叫 config.toml。**」这句助手回答：读会话文件，可以找到助手消息；启用了分页历史，还可以从分页库读到它的展示内容。打开会话列表时读到的是「查配置」这个标题，翻终端输入历史时读到的是你问的「配置文件叫什么？」。这些地方保存的粒度不同，因此用途也不同。

上述 JSONL 文件位于 Codex 主目录下；两个 SQLite 文件由 SQLite 目录配置决定，默认跟随 Codex 主目录。分页历史、终端输入历史或改名记录是否出现，取决于使用的模式、配置和操作。[数据库文件名](../../codex-rs/state/src/sqlite.rs#L54) · [数据库目录配置](../../codex-rs/core/src/config/mod.rs#L4642)

## 2. 正文长什么样：拆开一条 JSONL 记录

新线程先生成 `SessionMeta`。其中 `id` 是当前线程 ID，`session_id` 等于根线程 ID；遇到 fork 时，还可以看到 `forked_from_id`。根线程中这两个 ID 可以相同，分析父子线程时要按字段含义关联。头部还记录创建时的工作目录、时间、来源、CLI 版本、模型提供方等。文件按**本地日期**分目录，写入的行时间戳使用 **UTC**。[头部字段定义](../../codex-rs/protocol/src/protocol.rs#L3622) · [创建时的赋值](../../codex-rs/rollout/src/recorder.rs#L942) · [行时间戳](../../codex-rs/rollout/src/recorder.rs#L2105)

假设用户问「配置文件叫什么？」，助手调用工具后回答。下面只摘取这次交互的四条模型相关记录，省略线程头、事件及可选元数据。每一行都是独立 JSON 对象。

```jsonl
{"timestamp":"2026-12-10T02:00:00.000Z","type":"response_item","payload":{"type":"message","role":"user","content":[{"type":"input_text","text":"配置文件叫什么？"}]}}
{"timestamp":"2026-12-10T02:00:01.000Z","type":"response_item","payload":{"type":"function_call","name":"list_files","arguments":"{}","call_id":"call_7"}}
{"timestamp":"2026-12-10T02:00:02.000Z","type":"response_item","payload":{"type":"function_call_output","call_id":"call_7","output":"config.toml"}}
{"timestamp":"2026-12-10T02:00:03.000Z","type":"response_item","payload":{"type":"message","role":"assistant","content":[{"type":"output_text","text":"配置文件叫 config.toml。"}]}}
```

| 看哪个字段 | 从这四行能读出什么 |
| --- | --- |
| 外层 `type` | 四行都属于可构成模型历史的 `response_item`。同一文件还可出现 `session_meta`、`event_msg`、`turn_context`、`compacted` 等类型。 |
| 内层 `payload.type` | 两行是自然语言消息，另外两行分别是函数调用与执行结果。若只筛选 `message`，会漏掉助手得出答案的证据。 |
| `role` 与 `content[]` | 区分说话者及内容片段。例子中用户文本是 `input_text`，助手文本是 `output_text`。 |
| `call_id` | 第 2、3 行通过 `call_7` 配对，即使中间夹了其他工具记录也能关联。调用参数 `arguments` 保存为字符串，示例值为 `"{}"`。 |
| 行外壳与宿主元数据 | 写入器加上时间戳和可选的 `ordinal`；`response_item` 另可带同级 `metadata`。读旧记录时不能要求这些可选字段永远存在。 |

这段交互有 **2 条自然语言消息、1 次工具调用、1 个工具结果，共 4 条模型相关记录**。真实 rollout 还可能为同一操作记录面向客户端的事件，所以数全部 JSONL 行得到的是持久化记录数。实际做统计应先明确要数消息、调用、回合，还是事件。[外层编码](../../codex-rs/history/src/rollout_payload.rs#L51) · [消息字段](../../codex-rs/protocol/src/models.rs#L1160) · [调用字段](../../codex-rs/protocol/src/models.rs#L1224) · [结果字段](../../codex-rs/protocol/src/models.rs#L1275) · [行外壳](../../codex-rs/rollout/src/recorder.rs#L2096)

## 3. 从打开聊天到改名，每一步往哪里写？

沿用上面的例子。你在终端打开新聊天，问「配置文件叫什么？」，Codex 查了文件，回答「叫 config.toml。」。你最后把这段聊天命名为「查配置」。假设开启了终端输入历史，使用本地分页历史且两个数据库可用。下面按你的操作分步骤；一次操作触发的后台写入可以先后完成。

### 第一步：打开新聊天，准备正文文件

Codex 分配会话 ID，算出正文文件的位置，准备一条会话头，里面有 ID、创建时间、工作目录等。**此时允许先在内存里准备好，文件可以稍后才创建。** 等到首次需要保存时，写入器先写会话头，再写已经排队的记录。会话资料同步时，Codex 也从会话头提取创建时间、工作目录等，插入或更新 `state_5.sqlite` 的会话列表行。[准备路径和会话头](../../codex-rs/rollout/src/recorder.rs#L909) · [先写会话头](../../codex-rs/rollout/src/recorder.rs#L1899) · [提取列表字段](../../codex-rs/thread-store/src/thread_metadata_sync.rs#L265) · [写入会话列表](../../codex-rs/thread-store/src/local/update_thread_metadata.rs#L545)

### 第二步：你按下发送，同一句问题有三种用途

| 谁在什么时候写 | 写到哪里 | 本例实际写什么 |
| --- | --- | --- |
| 终端记录这次提交的输入时 | `history.jsonl`，追加一行 | `session_id`、提交时间 `ts`、`text = "配置文件叫什么？"`。以后在输入框里找回这句话时用。终端把这件事交给后台任务，关闭输入历史时跳过。[终端后台写入](../../codex-rs/tui/src/app/thread_routing.rs#L705) · [记录格式和开关](../../codex-rs/message-history/src/lib.rs#L62) |
| 会话接纳这条问题时 | 当前会话的 `rollout-*.jsonl`，追加用户消息 | 外层是 `response_item`，内容有 `role = user` 和问题原文。会话先记录到内存，再把待写条目交给本地写入器。这份数据用于重新打开对话、继续提问。[接纳输入](../../codex-rs/core/src/hook_runtime.rs#L834) · [组装正文记录](../../codex-rs/core/src/session/mod.rs#L4553) · [写成 JSON 行](../../codex-rs/rollout/src/recorder.rs#L2124) |
| 列表同步逻辑第一次观察到这条用户消息时 | `state_5.sqlite`，更新同一条会话行 | 如果相关字段还没设置，提取首条消息、预览及初始标题。对于这个简单文本，预览可以是「配置文件叫什么？」。以后再问第二个问题，首条消息字段仍指向第一个问题。[首条消息、预览及初始标题的取值](../../codex-rs/thread-store/src/thread_metadata_sync.rs#L383) · [保存字段](../../codex-rs/thread-store/src/local/update_thread_metadata.rs#L522) |

### 第三步：Codex 查文件、给答案，继续写正文

下面三条依次接在用户问题后面。写入器按会话串行处理普通追加，筛选需要保留的记录，把批次交给后台写入任务，并等待这次写入完成。下面只列和问答有关的条目，实际文件还可以有回合事件等记录。[普通追加路径](../../codex-rs/thread-store/src/local/live_writer.rs#L532) · [持久化筛选](../../codex-rs/rollout/src/policy.rs#L30)

| 什么时候 | 追加到同一个 `rollout-*.jsonl` 的内容 |
| --- | --- |
| 模型给出完整工具调用 | 工具名 `list_files`、参数和 `call_id = call_7`。[记录工具调用](../../codex-rs/core/src/stream_events_utils.rs#L388) |
| 工具交回执行结果 | `call_id = call_7`、结果 `config.toml`。调用和结果靠同一个编号配对。[收集和记录工具结果](../../codex-rs/core/src/session/turn.rs#L3246) |
| 助手的回答形成完整消息 | `role = assistant`，正文「叫 config.toml。」。关闭应用以后，这句话仍能读回来。[记录完成的响应项](../../codex-rs/core/src/stream_events_utils.rs#L464) |

### 第四步：已有正文后，整理成可以翻页的记录

这一步会随着前面的批次写入而发生。在支持即时更新的分页模式下，Codex 先等正文写入器确认，再读取新写好的那段文件，把可展示的数据整理进 `thread_history_1.sqlite`。一个回合可以分几批写入，用户翻页时就能按回合和顺序取数据。[先写正文、再更新分页数据](../../codex-rs/thread-store/src/local/live_writer.rs#L546) · [分批提交数据库事务](../../codex-rs/thread-store/src/local/thread_history_materialization_pipeline.rs#L26)

| 表 | 这轮问答写入或更新什么 |
| --- | --- |
| `thread_turns` | 一行对应这轮问答，记它属于哪段会话、回合 ID、状态等；结束后可记录完成时间。 |
| `thread_items` | 用户问题、助手回答等可展示条目各有自己的 ID、所属回合、排列顺序和 `item_json` 正文。界面可以按回合取出问题和回答。 |
| `thread_history_projection_state` | 保存正文处理到的字节位置和顺序位置。下次有新记录时，可以从上次的位置接着读。 |

这解释了为什么问答正文会出现在两个地方：会话文件保存按发生顺序追加的记录，分页库把这些记录整理成适合界面查询的行。两边的条目数也不要求相等。[三张表及索引](../../codex-rs/state/thread_history_migrations/0001_thread_history.sql#L1)

### 第五步：你把会话命名为「查配置」

这次操作按**同一个会话 ID** 更新两处。分页模式先在 `state_5.sqlite` 的 `threads.name` 写入「查配置」；然后向 `session_index.jsonl` 追加一行，字段是 `id`、`thread_name = "查配置"` 和 `updated_at`。如果后来改名为「配置文件位置」，数据库把同一行的名字更新为新值，名字索引则再追加一行。这个区别让你能同时理解“列表里为什么只看到一个当前名字”和“索引里为什么有两条命名记录”。旧版历史模式更新的是 `threads.title`。[两种模式的字段选择](../../codex-rs/thread-store/src/local/update_thread_metadata.rs#L587) · [分页模式改名 SQL](../../codex-rs/state/src/runtime/threads.rs#L737) · [追加名字索引](../../codex-rs/thread-store/src/local/update_thread_metadata.rs#L160)

如果你在发送第一句话之前就命名，分页模式还会先保存新会话的正文文件，再更新名字。这样，即使马上退出，也能重新打开这段已经命名的会话。[先命名时的保存顺序](../../codex-rs/thread-store/src/local/update_thread_metadata.rs#L104)

## 4. 第二天打开「查配置」，昨天的数据怎么用回来？

1. **打开会话列表。** Codex 读取会话资料，界面显示昨天起的名字「查配置」。选中它后就知道该用哪个会话 ID；本地存储可以据此找出正文路径。[查询会话列表](../../codex-rs/thread-store/src/local/list_threads.rs#L46) · [按 ID 找正文](../../codex-rs/thread-store/src/local/live_writer.rs#L99)
2. **往上翻，看昨天说过什么。** 在分页模式下，界面可以先查询这段聊天有哪些回合，再按回合读取一页条目。这样你能看到自己的问题「配置文件叫什么？」和助手回答「叫 config.toml。」。[读取回合](../../codex-rs/thread-store/src/local/thread_history/read.rs#L124) · [读取一页条目](../../codex-rs/thread-store/src/local/thread_history/read.rs#L206)
3. **接着聊，把旧记录放回内存。** 本地存储打开该会话的正文文件以便继续追加。核心读回有效历史，把昨天的问题、工具调用和结果、助手回答等装进当前会话。如果之前压缩过，就用保存的摘要及保留消息打底，再读入摘要之后的记录。[重新打开文件](../../codex-rs/rollout/src/recorder.rs#L983) · [重建历史](../../codex-rs/core/src/session/rollout_reconstruction.rs#L563) · [把结果放回内存](../../codex-rs/core/src/session/mod.rs#L2193)
4. **你发出“它的扩展名是什么？”。** Codex 把新问题接在昨天的对话后面。模型看到昨天回答里的 `config.toml`，就知道“它”指什么，可以回答“.toml”。新问答继续追加到原会话文件；输入历史和分页数据各自按第 3 节的条件更新。[组装当次请求](../../codex-rs/core/src/session/turn.rs#L2305) · [继续向当前会话追加](../../codex-rs/core/src/session/mod.rs#L5841)

仓库里有个冷恢复测试检验了这个先后顺序：关闭并移除旧线程，重新打开，发送一条新消息。模拟模型收到的最后两条正是**关闭前助手的最后一句话、重新打开后用户发来的新问题**。[关闭与恢复的测试](../../codex-rs/core/tests/suite/compact.rs#L5785) · [实际收到的最后两条](../../codex-rs/core/tests/suite/snapshots/all__suite__compact__compaction_cold_resume_after_completion.snap#L67)

## 5. 用仓库测试验证：文件里 3 行，为什么加载后只有 2 项？

`load_rollout_items_defaults_legacy_session_id` 在临时目录写入三行真实 JSONL，然后用正式的 `RolloutRecorder::load_rollout_items` 读取。下面是测试写入的数据与断言结果。[写入三行的测试](../../codex-rs/rollout/src/recorder_tests.rs#L294) · [读取与结果断言](../../codex-rs/rollout/src/recorder_tests.rs#L353)

| 文件顺序 | 写入的类型与关键字段 | 加载后的结果 |
| ---: | --- | --- |
| 1 | `session_meta`，包含 `id`，旧格式省略 `session_id` | 保留头部；加载出的 `session_id` 按兼容逻辑取线程 ID |
| 2 | `response_item / ghost_snapshot`，旧版快照记录 | 读取时识别为旧版快照并跳过；不会把它当作聊天消息 |
| 3 | `response_item / message`，助手正文 `hello` | 保留为一条消息 |

测试最后检查三件事：读出的会话 ID 正确；解析错误数为 **0**；返回的 **2 项**分别是会话头和助手消息。磁盘上原有的第 2 行只是被读取器跳过。因此，如果你要核对“昨天助手说了几句话”，应该看读出的助手消息，不能直接数文件行数。[读取器](../../codex-rs/rollout/src/recorder.rs#L1124) · [测试断言](../../codex-rs/rollout/src/recorder_tests.rs#L353)
