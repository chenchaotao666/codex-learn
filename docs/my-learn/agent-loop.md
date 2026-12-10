# Codex 的 Agent Loop：从一次用户请求到多次模型调用

假设用户说「修复失败的测试，改完后验证」。第一次模型响应可能只有一个运行测试的工具调用。此时模型还没看到失败日志。Codex 要等工具返回，把日志和原调用一起纳入会话历史，再发起下一次模型请求。模型这时才有依据决定读哪个文件、改哪一行。**让任务持续推进的是宿主程序里的循环，连接相邻两次模型调用的是可再次读取的历史。**

本文沿当前仓库提交 `fa16aac805` 的 Rust 实现追踪普通交互回合。文中的“多轮推理”指可以从客户端源码验证的多次模型请求，以及每次请求可见的输入。CLI 的使用场景可参阅[官方指南](https://learn.chatgpt.com/docs/codex/cli)。

## 1. 先分清三个生命周期

| 层次 | 负责什么 | 什么时候结束 |
| --- | --- | --- |
| 会话（Session） | 持有对话历史，接收用户提交的操作，例如新请求和中断 | 一次任务完成后，会话仍可接收下一条请求 |
| 用户回合（Turn） | 在同一个 turn ID 下处理这次任务，管理取消信号和待处理输入 | 普通路径完成收尾后发出回合完成事件，也有中断和错误路径 |
| 模型请求（Sampling request） | 基于当前历史、指令和工具定义取得一次响应，消费流式事件 | 模型流可发出 `ResponseEvent::Completed`；宿主还要处理本次产生的工具工作 |

读源码可以从 `RegularTask::run_turns` 开始。它把当前输入、回合上下文和子取消令牌交给 `run_turn`。核心循环在后者内部。外层还有一个容易忽略的检查：如果内层返回时恰好又有输入排队，且没有终止错误、预算耗尽或中断请求，外层可以沿用同一回合再次进入。这解释了用户在收尾时补充一句话为何仍有机会被接住。[会话操作入口](../../codex-rs/core/src/session/handlers.rs#L701) · [普通任务外层循环](../../codex-rs/core/src/tasks/regular.rs#L140) · [回合完成事件](../../codex-rs/core/src/tasks/mod.rs#L1134)

## 2. 一条工具调用如何变成下一轮输入

```mermaid
sequenceDiagram
    participant L as run_turn
    participant H as 会话历史
    participant M as 模型
    participant T as 工具运行时
    L->>H: 接纳用户输入，取当前历史
    L->>M: 发送历史投影、指令和工具定义
    M-->>L: 输出工具调用项（名称、参数、call_id）
    L->>H: 记录已完成的调用项
    L->>T: 调度工具并标记需要后续模型请求
    M-->>L: 本次模型响应完成
    T-->>L: 返回与调用关联的结果
    L->>H: 写入工具结果
    L->>M: 依据更新后的历史再次请求
    M-->>L: 给出答复，本次响应完成
    L->>L: 检查待处理输入和停止条件，收尾
```

图中展示一次正常调用。工具实际完成的时刻可以早于或晚于流末尾。阅读代码时，抓住下面三个交接点即可。

1. **构造请求。** `run_turn` 在循环边界接纳可处理的排队输入，然后调用 `run_sampling_request`。后者从历史快照取得适合当前模型输入模态的投影，并据此组装 prompt。下一步能看到哪些信息，由此刻的会话状态和投影决定。[回合循环](../../codex-rs/core/src/session/turn.rs#L566) · [历史快照与投影](../../codex-rs/core/src/session/turn.rs#L2163) · [组装请求](../../codex-rs/core/src/session/turn.rs#L2283)
2. **解释模型输出。** 流处理代码在一个输出项完成时调用 `handle_output_item_done`。遇到工具调用，宿主先记录调用项，构造工具 future，然后置 `needs_follow_up = true`。普通文本走消息完成路径。一条响应可以包含多个输出项，所以调用方用逻辑“或”累积这个标志；即使后面又出现文本，先前调用产生的后续工作仍然有效。[输出项分类](../../codex-rs/core/src/stream_events_utils.rs#L356) · [累积工具与继续标志](../../codex-rs/core/src/session/turn.rs#L3737)
3. **把执行结果交还模型。** 工具运行时按当前步骤的路由表执行调用，并把结果转成响应项。流处理器通过 `drain_in_flight` 收集输出，调用 `record_step_items` 写回。下一轮从更新后的历史取输入，模型便能把某个 `call_id` 的调用与其结果对应起来。[工具执行与结果转换](../../codex-rs/core/src/tools/parallel.rs#L142) · [收集并记录结果](../../codex-rs/core/src/session/turn.rs#L3246) · [返回前等待工具](../../codex-rs/core/src/session/turn.rs#L4214)

## 3. 谁决定继续，谁决定停止

下面是普通成功路径的伪代码。它保留了决定是否再调用模型的条件，省略了重试、压缩和特殊任务分支。

```text
循环：
    接纳本步骤可以处理的排队输入
    用当前历史请求模型，处理响应项，收集并记录工具结果
    如果本次响应要求后续步骤，或回合又收到待处理输入：
        继续循环
    执行停止钩子
    如果钩子要求继续：
        把反馈带入后续步骤，继续循环
    返回本回合的最后一条助手消息
```

源码中最值得停下来读的一行是 `let needs_follow_up = model_needs_follow_up || has_pending_input;`。左侧通常来自工具分支，右侧允许用户在耗时操作期间补充约束。进入判断前还会处理 worker 主动停止等特殊情况；准备结束时，停止钩子也有机会要求继续。因此 UI 上已有助手文本、模型响应流结束、整个用户回合结束，是三个可以分别观察到的时刻。[继续条件](../../codex-rs/core/src/session/turn.rs#L759) · [停止钩子与收尾分支](../../codex-rs/core/src/session/turn.rs#L893)

以“修复失败测试”为例，下面是一种可能的轨迹。每一行代表同一个用户回合中的一次模型请求。

| 请求 | 模型此时能看到什么 | 模型输出及宿主动作 |
| --- | --- | --- |
| 1 | 用户要求修复并验证 | 调用测试命令；宿主把退出码和失败日志写入历史 |
| 2 | 失败断言以及实际值、预期值 | 调用读取命令查看对应实现；宿主回填代码片段 |
| 3 | 断言与实现片段 | 请求修改文件；宿主回填补丁执行结果 |
| 4 | 补丁已经成功应用 | 再次运行目标测试；宿主回填测试结果 |
| 5 | 验证命令已退出，目标测试通过 | 输出修复说明；宿主检查排队输入和停止条件 |

这里“测试通过”是模型组织答复的证据。框架的普通停止条件关注是否还有后续工作，具体任务是否验收通过仍需结合工具结果判断。

## 4. 长任务会遇到哪些边界

| 情况 | Codex 如何处理 | 阅读入口 |
| --- | --- | --- |
| 同一响应产生多个工具调用 | 运行时查询工具的并行能力。允许并行的调用取得共享读锁，要求独占的调用取得写锁。流处理器用 `FuturesOrdered` 管理直接工具的 future，使并行执行与按提交顺序收集结果可以同时成立。 | [并发门控](../../codex-rs/core/src/tools/parallel.rs#L349) · [结果队列](../../codex-rs/core/src/session/turn.rs#L3411) · [并行行为测试](../../codex-rs/core/tests/suite/tool_parallelism.rs#L90) |
| 单条命令运行很久 | 使用 unified exec 时，命令可先返回进程会话 ID 和当前输出。后续 `write_stdin` 可用该 ID 轮询或输入。模型的一个步骤因此可以结束，而命令仍在运行；判断测试完成要看进程是否退出。 | [轮询和写入进程](../../codex-rs/core/src/unified_exec/process_manager.rs#L1008) |
| 对话历史逐渐占满窗口 | 开启自动压缩时，宿主可在回合前检查上下文，也可在还有后续工作时依据阈值压缩。后续请求从压缩后的历史重新取输入。压缩改变的是模型能读到的历史表示，回合可继续使用原 turn ID。 | [回合前检查](../../codex-rs/core/src/session/turn.rs#L274) · [回合中检查](../../codex-rs/core/src/session/turn.rs#L810) · [压缩执行入口](../../codex-rs/core/src/session/turn.rs#L1959) |
| 工具报错或模型连接失败 | 可反馈给模型的工具错误会变成失败响应项，模型下一步可以修正参数或换做法。致命工具错误走错误通道。模型响应流出错另有重试状态和策略；一次传输重试与模型读到新证据后采取下一步，是两个层次。 | [工具错误转换](../../codex-rs/core/src/tools/parallel.rs#L180) · [流错误与重试](../../codex-rs/core/src/session/turn.rs#L2434) |
| 用户补充要求或主动中断 | 补充输入可以在循环边界进入历史；主动中断则走单独的操作处理路径。取消令牌传给子任务和工具，等待中的普通回合也能观察到取消。具体工具的取消行为由运行时处理。 | [操作分发](../../codex-rs/core/src/session/handlers.rs#L846) · [工具子令牌](../../codex-rs/core/src/stream_events_utils.rs#L393) · [返回前检查取消](../../codex-rs/core/src/session/turn.rs#L4231) |

## 5. 用户在回合中发来新要求，或者点击停止，会发生什么？

假设 Codex 已向模型发出请求 R1，用户的原要求是「修复失败测试」。下面从同一个起点画出两种操作。R1、R2 表示同一用户回合里的第 1、2 次模型请求。表中的数字是示例状态，步骤序号只表示先后顺序。

### 补充要求：从输入队列到下一份 prompt

```mermaid
sequenceDiagram
    participant U as 用户
    participant Q as 回合输入队列
    participant L as Agent Loop
    participant M as 模型
    L->>M: R1 发送「修复失败测试」
    U->>Q: 补充「先只分析」
    Q->>Q: 入队并通知监听者
    opt 启用 InstantInterrupt 且 R1 仍在接收响应
        Q-->>L: 监听者触发步骤的 preempt 令牌
        L->>L: 提前收束 R1，等待必要的结算
    end
    L->>Q: 到达可取输入的循环边界
    Q-->>L: 取出「先只分析」
    L->>L: 处理输入钩子并写入历史
    L->>M: R2 首次带上「先只分析」
```

取一条具体路径：R1 只返回文字，步骤抢占关闭，输入钩子允许这条补充消息通过。

| 观察时刻 | 队列中的补充消息数 | 历史中有「先只分析」 | 最近发出的模型请求 |
| --- | ---: | --- | --- |
| ① 发出 R1 | 0 | 否 | R1，只含原要求 |
| ② 用户补充，宿主确认接收 | 1 | 否 | 仍是 R1 |
| ③ R1 收尾，检查是否继续 | 1 | 否 | 仍是 R1；此时 `false \|\| true` 成立 |
| ④ 下一步取出输入，完成历史记录 | 0 | 是 | 仍是 R1，R2 尚未发送 |
| ⑤ 发出 R2 | 0 | 是 | R2，包含原要求和补充要求 |

第③步中，`false` 表示模型没有请求工具等后续工作，`true` 表示宿主还有待处理输入。第④步可以用来排查“消息去哪了”：此时队列长度已回到 0，但消息已进入历史，将随 R2 发出。[继续判断](../../codex-rs/core/src/session/turn.rs#L759) · [取队列和记录历史](../../codex-rs/core/src/session/turn.rs#L566)

1. **确认消息属于哪个回合。** App Server 的 steer 接口调用 `steer_turn`。核心的 `steer_input` 在活动回合锁内检查任务是否存在、目标 turn ID 是否匹配，以及任务类型是否支持 steer。普通任务支持，专用 Review 和 Compact 任务在这里返回错误。这样，即使用户发消息时界面上的旧回合恰好结束，显式指定旧 ID 的消息也不会误投给新回合。[接口入口](../../codex-rs/app-server/src/request_processors/turn_processor.rs#L1339) · [接纳条件](../../codex-rs/core/src/session/turn_input.rs#L1089)
2. **入队，然后通知。** 普通用户输入会取得接纳顺序，连同附加上下文放进该回合的 `pending_input.items`。写入者先在锁内追加，再释放锁并发布活动通知。此时宿主已经接纳消息；R1 的 prompt 早已发出，里面仍然只有旧要求。[封装用户输入](../../codex-rs/core/src/session/turn_input.rs#L1168) · [入队与通知](../../codex-rs/core/src/session/input_queue.rs#L550)
3. **决定是否提前收束 R1。** 启用 `InstantInterrupt` 时，步骤有专用的 `preempt` 令牌。`watch_user_input` 先订阅通知，再检查队列，避免消息恰好到在“检查”和“开始监听”之间。发现待处理用户输入时，它触发该令牌。流处理器可提前收束旧响应，等待必要的响应结算，并要求后续采样。没有这个令牌时，普通路径在当前采样和工具收尾后检查队列。两种情况下，新文字都在后续模型请求中生效。[创建步骤令牌](../../codex-rs/core/src/session/mod.rs#L5046) · [观察队列](../../codex-rs/core/src/session/input_queue.rs#L452) · [处理抢占信号](../../codex-rs/core/src/session/turn.rs#L3483)
4. **将新要求真正交给模型。** 采样后，`model_needs_follow_up || has_pending_input` 决定普通路径是否继续。即使 R1 只返回文字，队列里有新输入也足以继续。在允许取队列的循环边界，`get_pending_input` 取出条目，`run_hooks_and_record_input_entries` 处理并记录输入，接下来的 R2 从更新后的历史组装 prompt。如果输入恰好在内层收尾时到达，`RegularTask::run_turns` 还会在退出前复查队列。[继续条件](../../codex-rs/core/src/session/turn.rs#L745) · [取出并记录](../../codex-rs/core/src/session/turn.rs#L566) · [退出前复查](../../codex-rs/core/src/tasks/regular.rs#L167)

**如果 R1 刚好生成了修改文件的调用呢？** 时间顺序决定结果。在 `AfterCompleteResponse` 模式且存在步骤抢占令牌时，缓冲的调用在派发前会拿回合状态锁，再检查是否已有新用户输入或抢占信号。如果补充要求先到，这个调用可以得到“派发前已中止”的结果，文件修改尚未执行。如果调用已执行并写入文件，新要求会影响后续决策，已经发生的写入仍然存在。这也解释了为什么不能把一句「先别改」当成撤销操作。[工具派发前的二次检查](../../codex-rs/core/src/stream_events_utils.rs#L393)

### 主动中断：从停止请求到终态事件

这张图选择一个容易忽略的时机：R1 已经返回工具调用，模型响应流也已结束，宿主仍在等工具。图中工具在协作退出宽限内完成收尾。

```mermaid
sequenceDiagram
    participant U as 用户
    participant S as 会话任务管理器
    participant L as Agent Loop
    participant T as 工具运行时
    L->>T: 派发 R1 产生的工具调用
    Note over L,T: 模型流已结束，宿主等待工具结果
    U->>S: 停止当前回合
    S->>S: 取走活动回合，取消任务令牌
    S-->>T: 取消信号传播到工具子令牌
    alt 工具已经完成并记录终态
        T-->>L: 交回已有结果
    else 运行中的工具走通用取消路径
        T-->>L: 中止调度，交回中止结果
    end
    L->>L: 收集结果，返回前发现回合已取消
    L-->>S: 返回 TurnAborted
    S-->>U: 收尾后发布回合中断事件
```

这条轨迹里，**工具调用数为 1，发给模型的请求数也为 1**。即使工具交回成功结果，返回前的令牌检查仍会终止回合，所以没有 R2。工具结果描述那一次调用发生了什么，回合终态描述整个任务为何结束，两者可以分别是“成功”和“中断”。[工具完成与取消竞争](../../codex-rs/core/src/tools/parallel.rs#L439) · [收集工具后检查回合令牌](../../codex-rs/core/src/session/turn.rs#L4214)

1. **定位并摘下活动回合。** 对带 turn ID 的 `turn/interrupt`，App Server 核对目标并协调终态回复。核心收到 `Op::Interrupt` 后调用 `interrupt_task`，在锁内取走活动回合，释放锁后异步清理。此后新的 steer 不能继续投递给这个已摘下的回合。[接口与目标校验](../../codex-rs/app-server/src/request_processors/turn_processor.rs#L1693) · [核心分发](../../codex-rs/core/src/session/handlers.rs#L852) · [取走活动回合](../../codex-rs/core/src/tasks/mod.rs#L684)
2. **让等待中的工作醒来。** 清理代码调用 `task.cancellation_token.cancel()`。普通任务把子令牌传给 `run_turn`，工具调用也从自己的执行上下文派生子令牌。父令牌取消会传给子令牌；取消单个子令牌不会向上传播。模型流的异步接收同时等待数据和令牌，回合取消能够唤醒正在等网络事件的任务，即使模型一直没发下一个 token，也有机会退出等待。[回合子令牌](../../codex-rs/core/src/tasks/regular.rs#L156) · [工具子令牌](../../codex-rs/core/src/stream_events_utils.rs#L393) · [流等待与取消分支](../../codex-rs/core/src/session/turn.rs#L3483)
3. **按工具所处阶段收尾。** 正在等运行时就绪或并发锁的调用可以在进入 handler 前中止。对已经派发的调用，运行时同时等待执行结果和取消信号。如果 handler 声明会自行处理取消、已有终态，或者执行句柄已经完成，运行时等待它交回结果。其他情况下可以终止调度任务，并为被中止的调用生成对应结果。这里终止的是受管理的执行任务；文件写入等外部副作用可能已发生，已启动的 unified exec 进程也可能仍在运行。[派发前等待](../../codex-rs/core/src/tools/parallel.rs#L336) · [运行中取消与结果](../../codex-rs/core/src/tools/parallel.rs#L439) · [单独清理后台终端的入口](../../codex-rs/core/src/session/handlers.rs#L167)
4. **收集已完成的工作，发布中断终态。** 正常获得收尾机会时，采样层收集在途工具结果，再检查回合令牌并返回 `TurnAborted`。这次检查覆盖了“模型流已结束，用户恰好在等工具时按了停止”的窗口。任务管理层还设有兜底：相关发布工作完成后，这一版本给任务 100 ms 的协作退出宽限，超时便调用 `handle.abort()`。随后按条件记录中断标记、刷新会话记录、运行中断钩子，并发布 `EventMsg::TurnAborted`。100 ms 只限定其中的等待步骤，不能用来推算从点击到界面显示停止的总时长。[采样层收尾](../../codex-rs/core/src/session/turn.rs#L4214) · [宽限值](../../codex-rs/core/src/tasks/mod.rs#L87) · [超时兜底](../../codex-rs/core/src/tasks/mod.rs#L1344) · [中断终态](../../codex-rs/core/src/tasks/mod.rs#L1424)

回到例子：如果用户发「先只分析」，要追踪的是**哪一次模型请求首次包含这条要求，以及旧调用是否已经派发**。如果用户点击停止，要追踪的是**当前任务何时观察到取消、哪些工具已经产生结果，以及回合何时发布终态**。这两组问题也对应源码中两个不同信号：步骤的 `preempt` 负责为新输入让出下一次决策机会，任务的 `cancellation_token` 负责结束整个回合。

## 6. 自己实现时，先打通哪条路径

先用一个假模型和一个只读工具实现两次请求：第一次让模型输出带 `call_id` 的工具调用，第二次检查发给模型的历史里是否同时存在这次调用和匹配的结果，然后返回文本。这个测试能直接发现“工具运行成功，模型却始终看不到结果”的错误。

接着把假工具改成延迟返回，在等待期间提交第二条用户输入。检查结果是否只记录一次、补充要求能否进入后续请求、回合完成事件是否晚于工具收尾。最后再加入并发、压缩和重试。这样每多引入一种机制，都能观察它对同一条“调用 → 结果 → 下一次决策”路径产生了什么影响。
