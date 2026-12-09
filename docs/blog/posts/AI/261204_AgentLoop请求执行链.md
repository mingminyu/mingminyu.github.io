---
date: 2026-12-04
categories:
    - AI
tags:
    - AI
    - Agent
    - Pi SDK
---

# 一次 prompt() 如何驱动多轮交互：低层 Agent 与 Agent Loop 内核｜Pi SDK（3.3）

> **第16章　一次 Agent Loop 请求的完整执行链**
>
> 本文隶属于《Pi SDK 深入解析》第三篇：低层 Agent 与 Agent Loop 内核（3/6）
>
> **原文**：[一次 prompt() 如何驱动多轮交互：低层 Agent 与 Agent Loop 内核｜Pi SDK（3.3）](https://mp.weixin.qq.com/s/fOYTTRCg2PPGwQEZIc7BDg) · 作者：阿paul的解构实验 · 公众号：阿Paul的解构实验室 · 2026-12-04

本文隶属于《Pi SDK 深入解析》第三篇：低层 Agent 与 Agent Loop 内核（3/6）

用户提出一个需要查资料的问题，模型先请求工具，工具返回结果后，模型再生成回答。一次 `prompt()` 调用怎样完成这几轮交互？每轮什么时候转换消息，工具结果什么时候写入记录，又由谁决定继续请求还是结束？组织这些步骤的驱动过程就是 Agent Loop。

本章分析 `pi-agent-core` 的低层循环函数 `agentLoop` 与 `agentLoopContinue`。`Agent` 在它们外面处理运行互斥、失败和状态更新，模型请求与工具执行则由这两个函数驱动。下面沿一次调用追踪准备、请求、工具执行和结果回填，重点看每轮之后如何决定继续或结束。

理解这条执行链的直接用途，是把运行现象定位到具体步骤。宿主可配置点——准备钩子、轮决策钩子、工具钩子、两条输入通道——每个都对应链路上的特定步骤；不知道链路，就说不清自己的代码何时运行、能影响什么。本章先给出执行链总图，再用固定提交上的一次两轮真实运行（真实循环函数加模型替身）逐项落实每个时点，之后沿链分节展开。

<!-- more -->

## 1. 一次两轮运行的全貌

一次简化运行的完整过程：调用者预置一条输入消息发起运行；首轮模型请求带上全部消息，返回一条带工具调用的响应；工具执行，结果写回记录；第二轮请求带上更新后的全部消息，返回纯文本；运行结束。这条简化过程是全章的地图，接下来用一次真实运行的观察记录，把每一步在链路上的确切位置和消息写入时点标出来。

先固定两个概念。**一次运行**是对 `agentLoop` 或 `agentLoopContinue` 的一次调用：从入口准备开始，到某个出口返回为止。**一轮（turn）**是从 `turn_start` 事件到 `turn_end` 事件之间的处理，源码类型注释写作「a turn is one assistant response + any tool calls/results」。正常完成的一轮恰包含一次模型请求，加上对这次响应的消费、工具执行与结果回填；本节实测与后文各节的分支实测都一一验证这个对应。有一类情况会打破它：请求前的准备钩子或流函数抛错时，这一轮没有走完，也就没有对应的 `turn_end`——异常路径留到第 5 节的出口清单一并处理，此前各节先按正常完成的轮次讲述。

一次运行里消息记录怎么变，两轮运行的四个时点就能看清（下表的长度与内容都出自本节末尾的实测）：

| 时点 | 运行记录（`context.messages`） |
| --- | --- |
| 起点 | `[user]`（预置一条） |
| 第一次请求前 | `[user, system]`——多出运行起点的工具集声明（第 2 节讲它的来由） |
| 第二次请求前 | `[user, system, assistant, toolResult]`——第一轮的产物已入账 |
| 运行结束 | `[user, system, assistant, toolResult, assistant]`——第二轮响应入账 |

起点多出的 system 与结尾的 assistant 都不是调用者写的。运行结束后，返回清单 `newMessages` 的角色序列是 `[system, assistant, toolResult, assistant]`，与调用者数组的第 2 到第 5 条逐项同一引用——返回清单与运行记录是同一批对象上的两个列表。

把这个过程画成一张总图（图 16-1）。一次调用分两层：外层从入口准备走到最终出口；内层一轮一轮地推进，每轮先处理准备工作和待追加消息，再请求模型、把响应写入记录；响应含工具调用时，循环执行工具、把结果写入记录，随后结合轮决策、工具结果和输入通道的消息决定是否继续。这些条件都不要求继续时，循环还会检查跟进消息，以及本轮尚未满足的 `continue` 决策，然后才结束运行。「循环走不走下一轮」因此可能到循环将要自然停止时才最终定论——第 5 节展开判定序列的每一步。

![图 16-1　一次两轮运行的执行链总图](https://mmbiz.qpic.cn/mmbiz_jpg/bFooSjc1pDjZJWjUuplja5R8MOuia5yQNnfCgzRXjLF1GrlJWxjJk66Qoykn9MNibFOsMwrUg5mu7uibNPAt4iaRXepLYuwwbGjHIePcVKE1ibfg/640?wx_fmt=jpeg&from=appmsg){ loading=lazy }
/// caption
图 16-1　一次两轮运行的执行链总图：运行级外层套轮级内层；事件位置与记录增长时点同轨；判定分轮内决策与内层退出后的检查两层
///

总图上的每个时点，接下来用一次真实运行的观察记录逐项落实。观察装置：真实的 `runAgentLoopContinue`（低层循环的继续入口），模型响应换成遵守流函数契约的脚本替身——按调用次序回放两轮预排的流式响应，第一轮文本增量加一个工具调用，第二轮纯文本增量；工具是一个最简单的 `echo`；转换函数用直通实现（这里只保持链路真实经过转换步骤）。装置在每个事件发出时取一次运行记录（即前文的对话历史）的长度与末条引用，另给转换函数套一层计数与快照包装，第 3 节用这些数字核对「每轮重新转换」。本章代码块分三类：标明「源码节选」的是固定提交的原始代码；本章离线运行过的检查，出现时会说明装置；标明「结构示意」的没有运行过。

```typescript
// 装置节选：真实 runAgentLoopContinue + 脚本替身 streamFn（回放预排的流式响应）
const callerMessages: AgentMessage[] = [mkUser("observe the loop", 1_000)];
const context: AgentContext = { messages: callerMessages, tools: [echoTool()] };

// 转换观察包装：等价包装——计数、记调用时刻的记录长度、拍快照，仍调用直通实现
let convertCalls = 0;
const convertAt: number[] = [];
const convertSnapshots: AgentMessage[][] = [];
const wrappingConvert = (messages: AgentMessage[]): Message[] => {
  convertCalls++;
  convertAt.push(callerMessages.length);
  convertSnapshots.push(messages.slice());
  return identityConverter(messages);
};
const config: AgentLoopConfig = { model: createModel(), convertToLlm: wrappingConvert };

const timeline: { event: AgentEvent; callerLength: number }[] = [];
const emit: AgentEventSink = (event) => {
  timeline.push({ event, callerLength: callerMessages.length }); // 每个事件时点读记录
};

const newMessages = await runAgentLoopContinue(context, config, emit, undefined, streamFn);
```

这次运行发出 19 个事件。把每个事件时点的运行记录长度排开，就得到这条链的原始观察记录（起点预置一条 user，故初始长度为 1）：

| # | 事件 | 时点记录长度 | 此刻记录末条 |
| --- | --- | --- | --- |
| 0 | `agent_start` | 1 | 预置 user |
| 1 | `turn_start` | 1 | 预置 user |
| 2–3 | `message_start`/`message_end`（system） | 1 | 预置 user（声明消息事件对先发，入账在后） |
| 4 | `message_start`（assistant） | 3 | 流式起始的部分消息（已入账，见下） |
| 5–6 | `message_update` ×2 | 3 | 部分消息被逐次原位替换 |
| 7 | `message_end` | 3 | 最终 assistant 消息（同一条记录位） |
| 8–9 | `tool_execution_start`/`tool_execution_end` | 3 | 最终 assistant 消息（执行期间记录不变） |
| 10–11 | `message_start`/`message_end`（toolResult） | 3 | 最终 assistant 消息（事件对先发，入账在后） |
| 12 | `turn_end` | 4 | 工具结果已回填 |
| 13 | `turn_start` | 4 | 工具结果（第二轮无新输入入账） |
| 14 | `message_start`（assistant） | 5 | 第二轮部分消息 |
| 15–16 | `message_update`/`message_end` | 5 | 原位替换至最终消息 |
| 17 | `turn_end` | 5 | 第二轮 assistant 消息 |
| 18 | `agent_end` | 5 | 第二轮 assistant 消息 |

这份记录先确立两个事实。其一，**正常完成的一轮恰一次模型请求**：替身被调用 2 次，`turn_start` 与 `turn_end` 各 2 个，一一对应——开篇对「轮」的界定在实测中成立。其二，**记录在事件之间的特定时点增长**：第 2 号事件时声明消息还没入账，第 4 号事件时部分响应已经入账，第 10–11 号事件时工具结果还没入账、到第 12 号 `turn_end` 时已在——「观察回填」不是独立于工具执行的一步，而是工具批次的收尾动作。哪些时点写什么，正是本章接下来逐段讲清的内容。

有了总图与实测记录，本章按这条执行链逐节分析：第 2 节入口与运行起点，第 3 节模型请求段，第 4 节工具执行与观察回填，第 5 节继续还是结束的判定，第 6 节把全链宿主可配置点收拢成一张表。

## 2. 入口与起点：agentLoop 与 agentLoopContinue

循环有两个入口，分工在签名上就分开了：`agentLoop(prompts, context, config, signal, streamFn)` 携带新输入发起运行；`agentLoopContinue(context, config, signal, streamFn)` 不带输入，从既有 `context.messages` 继续——JSDoc 自述用于重试（retries）：上下文里已经有 user 消息或工具结果，再让模型生成一次。`Agent` 的两个启动方法各接一个：`prompt()` 走前者，`continue()` 走后者（运行互斥在这一层之上）。

**继续入口有前置校验，新输入入口没有。**`agentLoopContinue` 检查两件事，违反即抛错（本章实测，装置同第一节）：

```typescript
// 节选自实测检查：两条前置校验的精确行为
expect(() => agentLoopContinue({ messages: [] }, config, undefined, noopStream)).toThrow(
  "Cannot continue: no messages in context",
);
expect(() =>
  agentLoopContinue({ messages: [mkAssistant([], "stop", 1_000)] }, config, undefined, noopStream),
).toThrow("Cannot continue from message role: assistant");
```

记录为空不许继续；末条是 assistant 也不许继续。第二条检查的是消息角色：JSDoc 契约要求末条消息经 `convertToLlm` 转换后是 user 或 toolResult 形态，否则 provider 会拒绝请求，而转换结果要到请求时才能确定——契约原文说「这无法在此处校验」。入口能就地检查的只有当前角色是不是 assistant；这项检查拦不住「角色不是 assistant、转换后仍不合法」的情况，它不保证转换结果合法。导出包装抛同步异常；`runAgentLoopContinue`（不带包装的形态，下文马上讲到）同一检查以 Promise 拒绝到达。`agentLoop` 对空记录不做校验——实测空 `messages` 加空 `prompts` 正常完成一轮（模型直接收到空上下文）。校验的不对称是入口分工的一部分：继续入口拿不到新输入，只能对既有记录提要求。

**一个入口复制新数组，另一个直接使用调用者的原数组——这是低层直用者要知道的结构性事实。**`agentLoop` 在起点构造新数组：运行中的全部追加（响应入账、工具结果回填）落到新数组上，调用者的原数组不被触碰；`agentLoopContinue` 直接引用调用者的数组：运行中的每次追加就是调用者数组在增长。实测对照（单轮纯文本响应，装置同第一节）：

```typescript
// 节选自实测检查：同一份单轮装置分别驱动两个入口
// agentLoop 形态：传入 prompts，调用者数组预置 [user]
expect(callerArray.length).toBe(1);            // 运行结束：仍是 1——拷贝语义
expect(newMessages1.map((m) => m.role)).toEqual(["user", "assistant"]); // 返回清单以输入开头

// agentLoopContinue 形态：调用者数组预置 [user]
expect(callerArray2.length).toBe(2);           // 运行结束：assistant 已追加——引用语义
expect(newMessages2.map((m) => m.role)).toEqual(["assistant"]);         // 清单只含运行新增
```

转换输入是活引用、运行随推进继续追加——观察到的这个现象，机制在这里：转换收到的正是 `agentLoopContinue` 路径下被直接引用的调用者数组。`Agent` 类的用户观察不到这个差别——两条路径进入循环前都先做了上下文快照（`messages` 与 `tools` 各取浅拷贝，构造选项的转发也发生在这一步）；直接使用低层函数、又把自己持有的数组传给继续入口的宿主，会看到数组被运行持续追加。返回清单的范围也随入口不同：`agentLoop` 的 `newMessages` 以起点输入（可能含工具变更声明）开头，`agentLoopContinue` 的 `newMessages` 只含运行中新增的消息——第一节实测的 `[system, assistant, toolResult, assistant]` 正是后者的返回清单，起点声明消息本身也算运行新增，排在首位。

**两个入口各有一个不带事件流包装的对应形态，而那才是 `Agent` 实际调用的。**`agentLoop`/`agentLoopContinue` 返回 `EventStream`（事件流，pi-ai 的异步事件通道）：调用方 `for await` 逐个收事件，`agent_end` 事件的 `messages` 字段就是最终结果，`await stream.result()` 取到的也是它。对应的 `run` 前缀形态 `runAgentLoop`/`runAgentLoopContinue` 同样公开导出，区别是不构造事件流、以一个 `emit` 回调接收事件、直接返回消息数组的 Promise——`Agent` 类走的是这一形态（事件归约就由这个回调承担）。 要事件流的低层直用者用前者，自己管理事件处理的是后者。这个区分在失败路径上有实际后果，第 5 节的出口清单会把两种低层失败形态实证一遍。

入口之后、首轮请求之前，还有一段运行起点准备，核心是工具集变更的声明。`context.tools` 是运行时可执行的工具集，运行记录里的 system 声明是模型可调用的工具集。循环根据消息记录里已有的工具声明，计算模型当前看到的工具集，再与 `context.tools` 比较。这项检查在运行起点和每轮请求前都会执行；即使本轮没有新的输入消息，也会检查。发现差异时，循环把 `toolsAdded`、`toolsRemoved` 写入待追加的 system 消息；待追加消息里已有 system 时，差分整组替换进那条消息；没有现成的 system，就新建一条工具声明。没有差异时，不产生消息也不发事件。第一节实测里第 2–3 号事件那条 content 为空、`toolsAdded: [echo]` 的 system，就是这么来的：预置记录里没有任何工具声明，而 `context.tools` 带了 `echo`，差分即「新增 echo」。差分在运行起点执行一次；此处补上它的执行频率——它还在每轮请求前执行，所以 `prepareNextTurn` 这类钩子换掉的 `context.tools`，会在下一轮的消息写入步骤被重新核对（第 3 节）。

起点准备完成，事件序是 `agent_start` → `turn_start` → 起点消息逐条 `message_start`/`message_end`。注意 `turn_start` 在起点消息之前：按「轮＝turn_start 到 turn_end」的界定，输入消息的入账属于轮内的第一步，不在轮外。两个入口的差别到此收拢成一张表：

|  | `agentLoop` | `agentLoopContinue` |
| --- | --- | --- |
| 输入 | `prompts` 携新输入 | 无，从既有 `context.messages` 继续 |
| 前置校验 | 无 | 记录非空且末条非 assistant，违反即抛错 |
| 调用者数组 | 拷贝新数组，原数组不动 | 直接引用，运行追加可见 |
| 起点消息事件 | 声明消息＋输入逐条入账 | 无（声明消息随首轮消息写入步骤发出） |
| 返回清单 | 以起点输入开头 | 只含运行新增 |
| 事件流包装形态 | `EventStream`（`agent_end.messages` 即结果） | 同左 |
| `run` 对应形态 | `runAgentLoop`（回调收事件，`Agent` 实际调用） | `runAgentLoopContinue` |

链路进入循环体。下一节从「每轮请求怎么发出」开始。

## 3. 一轮的模型请求段：每轮重新执行上下文转换

进入一轮内部。首轮从起点准备直接开始；非首轮在这之前多出轮间准备。把一轮从轮间准备到响应入账的完整步骤排开（源码核验的执行序，钩子的契约文本见类型定义）：

1. 轮间准备与引导消息读取（仅非首轮）。`prepareNextTurn` 在上一轮工具结果结算之后、本轮 `turn_start` 之前调用，入参汇集上一轮的四样状态（当轮消息、工具结果、`context`、返回清单），返回一份轮更新快照——整体替换 `context`、把 `messages` 作为待追加消息交给本轮的消息写入步骤、按需替换 `model` 与思考级配置。JSDoc 与源码注释都点明这一步可以长时间运行，举的例子是压缩长上下文（compaction）一类的整理工作；正因为可能耗时，它运行期间新排队的引导消息，会在它结束后补一次通道读取再进本轮。下文第 6 节把两条通道的全部读取位点收拢。
2. `turn_start`，消息写入。 本轮要进记录的消息（准备钩子追加的、通道取回的）在这里写入：先做第 2 节的工具集差分检查（有差异才有声明消息），再逐条发 `message_start`/`message_end`，最后把消息追加到运行记录与返回清单两个列表——第一节实测第 2–3 号事件与「事件对先发、写入在后」的时点差就是这一步。
3. 请求前准备 `prepareRequest`。 在每次模型请求前调用（首轮也在内），此时待追加消息已全部入账。循环会等待它完成，并使用它返回的 `{context, model, thinkingLevel}`——返回后本次请求即用新值。它没有独立的追加消息返回字段；完成后，循环也不会在本次请求前再次读取引导队列——其间排队的引导消息等下一次正常读取，本次请求不含。它与 `prepareNextTurn` 的分工是：后者只在非首轮的轮与轮之间执行，可以长时间运行、可以追加消息。
4. 上下文转换。 运行记录先经 `transformContext`（配置了才调用），再经 `convertToLlm` 转换，最后经 `normalizeContext` 整理成请求上下文——每轮请求都重新执行。
5. 认证解析。 每次请求在转换之后、调用流函数之前，经 `getApiKey(provider)` 解析一次 API key：返回空值时使用构造时的 `config.apiKey`；函数抛错或 Promise 拒绝会使本次调用失败（契约要求实现方不得抛错）。每请求解析一次的动机是短时令牌：长任务的工具执行阶段可能超过令牌寿命，请求前现取才能拿到有效的。
6. 流式请求与消费。 转换结果交给流函数，响应在消费循环里逐事件处理（下文本节展开）。

第 2—6 步每轮重复执行——每次模型请求都走一遍准备、转换、认证与消费。开篇装置的转换观察把「每轮重新转换」落实成了数字：转换函数被调用 2 次。第一次调用时，记录里是 user 和工具声明两条消息；第二次调用时，记录还增加了首轮 assistant 和 toolResult，共四条。两次传给转换函数的是同一个运行消息数组（继续入口直接引用调用者数组，运行结束后同一引用已长到 5 条）；实验的直通转换用 `filter` 返回新数组，替身流函数收到的两个数组因此分别保持 2 条和 4 条，运行记录随后的追加不改变它们。这几组观察合起来的结论是：**运行记录是循环持续写入的工作数组；每次请求，循环把当时的记录经转换交给流函数，转换的返回值不写回记录。**

响应到达后怎样进入记录，是这一段最值得放慢的地方。消费循环的源码节选（`streamAssistantResponse` 内，固定提交）：

```typescript
for await (const event of response) {
  switch (event.type) {
    case "start":
      partialMessage = event.partial;
      context.messages.push(partialMessage);      // 部分消息立即入账
      addedPartial = true;
      await emit({ type: "message_start", message: { ...partialMessage } });
      break;
    case "text_delta": /* 及其余增量事件 */
      if (partialMessage) {
        partialMessage = event.partial;
        context.messages[context.messages.length - 1] = partialMessage;  // 原位替换
        await emit({ type: "message_update", assistantMessageEvent: event, message: { ...partialMessage } });
      }
      break;
    case "done":
    case "error": {
      const finalMessage = await result();
      if (addedPartial) {
        context.messages[context.messages.length - 1] = finalMessage;   // 最终替换同一位
      } else {
        context.messages.push(finalMessage);
      }
      // 省略：若部分消息未入账过，此处先补发一次 message_start
      await emit({ type: "message_end", message: finalMessage });
      return finalMessage;
    }
  }
}
```

对照第一节的观察记录：第 4 号事件时长度已是 3——流函数刚发出起始的部分消息（partial，生成中的消息），循环就把它 push 进了记录，然后才发 `message_start`；第 5–6 号事件长度不变、末条引用逐次换成新的部分消息——每个增量事件原位替换最后一条记录；第 7 号 `message_end` 时最终消息替换同一条记录位。整个流式期间记录里始终只有一条 assistant 记录位在滚动更新，如图 16-2。

![图 16-2　响应消息的入账时序](https://mmbiz.qpic.cn/mmbiz_jpg/bFooSjc1pDiaj7yk6Sia2K5ia3UtLeHtmbqEyFC6DzOPc5I2seUQJk7KKmU7dibsrwLQbOCwb2ttasA87JXBfmf6ziaw1OfDNzjm8CicKibyic5QDpI/640?wx_fmt=jpeg&from=appmsg){ loading=lazy }
/// caption
图 16-2　响应消息的入账时序：起始部分消息即入账（长度 +1），每个增量事件原位替换最后一条记录，最终消息替换同一条记录位；三个时刻各配一个 message 事件
///

这回答了「流式进行中读 `state` 会看到什么」：看到的是当时的部分消息，不是空、也不是完整消息。还有一条容易漏的细节：循环把本次请求配置的 `thinkingLevel` 写入最终消息（无配置记为 `"off"`）——记录里存的是请求级别，无论流函数实际响应什么。此外，两类消息的入账时点方向相反：输入类消息（声明、排队取回的）先发事件对、后入账；assistant 部分消息先入账、后发事件。排查时序问题时按类区分。

响应入账后，`stopReason` 决定链路走向，分为三种情况（源码核验）：

| `stopReason` | 链路走向 | 后续 |
| --- | --- | --- |
| 正常（`stop`、`toolUse` 等） | 从响应提取 toolCall 批次，进入工具执行段 | 第 4 节 |
| `length`（输出被截断） | 整批工具调用不执行，全部转为错误结果 | 第 4 节的截断保护 |
| `error` / `aborted` | 直接结束本次运行：构造空工具结果的轮摘要，`finishTurn` 仍被调用但返回值不检查（决策被忽略），`turn_end`（`toolResults` 为空）→ `agent_end` → 返回 | 第 5 节出口清单 |

错误与取消的响应不再进入工具段、不读取任何队列，直接发出结束事件并返回——README 把这类响应称为「保持硬退出」。 `finishTurn` 在错误轮仍被调用（宿主在这个钩子里做的轮末记录照常运行），但它的继续或结束决策此时没有效力。这里只陈述链路级的分流事实。正常路径的下一站是工具执行段。

## 4. 工具执行段与观察回填

模型一条响应可能带多个 toolCall：批次提取是按内容类型过滤（`content.filter(c => c.type === "toolCall")`），提取结果整批交给执行段。执行段先过一道与校验互补的保护。

**截断保护：`length` 批次整批不执行。** 流式工具调用的参数解析会尝试从不完整的 JSON 中恢复参数——截断的消息可能产出「内容不完整、却能通过解析和校验」的参数。这样的参数校验拦不住（格式没错），执行又不安全，所以源码的选择是整批不执行：每个 toolCall 走完整的事件形态（`tool_execution_start` → 合成错误结果 → `tool_execution_end` → 结果消息事件对），错误文案直接写明「was not executed: the response hit the output token limit……Re-issue the tool call with complete arguments」，终止标志（`terminate`）不置位。工具继续条件因此仍然成立；只要轮决策没有要求结束，循环会再发一次请求——模型收到这批错误结果后得以重发完整的调用。本章实测的这个分支（装置见第五节，第一轮预排响应换成 `stopReason: "length"` 双 toolCall）：工具执行计数 0，两条结果 `isError: true`，替身被调用 2 次——保护路径与重发机会同时得到确认。

正常批次的执行分顺序与并行两种形态：循环配置为 `sequential`，或批次中任一目标工具自己的执行模式是 `sequential`，整批顺序执行；否则默认并行（执行与调度机制的展开不在本章范围）。无论哪种形态，批次执行完成后，全部结果都按 assistant 消息中的调用顺序（源序）回填——批次内部以什么形态执行，不改变结果进入记录与返回清单的次序。

**单个调用的内部是一条固定步骤链**（源码核验；每步的契约细节不在本章展开）：

1. 按名字在 `context.tools` 中查找；未找到，立即产出「Tool not found」错误结果。
2. prepareArguments——工具自带的参数预处理函数，有则先运行。
3. 参数校验——验证函数在此：预处理之后、前置钩子之前。
4. beforeToolCall——宿主前置钩子；可以拦截（返回错误结果，可同时置终止标志）。
5. tool.execute——执行；执行中的增量经 `tool_execution_update` 事件外发；抛错被捕获转为错误结果。
6. afterToolCall——宿主后置钩子，按字段覆盖结果（内容、细节、用量、终止标志、错误标记）。
7. 结果落地——构造 `ToolResultMessage`（前文的构造链路），发结果消息事件对。

这条步骤链有一个统一的失败归宿：**六类失败——工具未找到、参数预处理抛错、校验失败、前置钩子拦截或抛错、执行抛错、后置钩子抛错——全部转成 `isError: true` 的工具结果消息，循环不因任何一类退出。** 工具层的失败从不写进 `errorMessage`——这条结论的机制就在这条链上：错误在这里被构造成结果消息，记录位置是对话历史中的工具结果。工具失败会作为结果交给模型（模型读错误、修正、重试），本身不会要求整个运行结束。如果宿主规定「任一工具失败就结束本次运行」，正确的方式是在 `finishTurn` 里检查本轮的工具结果并返回 `{ action: "end" }`（第 5 节）——终止标志和抛错都做不到这件事，原因见下。

本批工具全部执行完成后，统一回填：全部结果按源序批量 push 进运行记录与返回清单两个列表——第一节实测第 10–11 号事件时结果还不在记录里、第 12 号 `turn_end` 时已在，就是「批次事件先行、全部完成后批量入账」的时点表现。成功结果的 `isError` 是显式的 `false`，不是省略字段——消费方读到的是确定的布尔值，无需按字段缺省特判。

终止标志影响的是批次是否触发下一轮：批次非空且**全部**结果的 `terminate` 为 `true`，循环才清除「还有工具调用」这个继续条件——前置钩子、后置钩子、工具结果三处都能置位，混合批次（部分置位）不清除条件、照常继续。标志不清除其他继续条件：排队消息、轮决策的 `continue`、跟进消息都还能使运行继续，所以它不直接结束运行（第 5 节把全部条件排开）。本章实测的对照（装置见第五节，双工具批次）：两个工具都置位时，两工具各执行一次、替身只被调用一次；只有一个置位时，替身被调用两次——全部置位才清除继续条件，一条断言一个行为。

工具段结束，一轮还剩最后一件事：走不走下一轮。判定是下一节的对象。

## 5. 继续还是结束：判定点与条件

循环的主体是两层 `while`：内层的条件是「工具批次仍要求继续，或还有待追加的排队消息」；外层没有固定条件，由内层退出后的检查决定是否结束。一轮工具结果写入后，到下一次模型请求之间，判定按固定序列走完（源码核验）：

1. 轮决策 `finishTurn`。 每轮工具结算后、`turn_end` 前调用，入参是当轮完整上下文。返回三种值：`end`——`turn_end` 之后立即发 `agent_end` 返回，其后全部步骤（通道读取、轮间准备）跳过；`continue`——记一次「显式要求继续」，但若工具继续条件仍在、或轮后从引导通道取回了消息（两者都会使循环进入下一轮），这次要求随即清除、不加额外请求；不表态——正常调度。
2. 轮后读取引导通道。 调用 `getSteeringMessages`：取回消息就先保存、内层继续——保存的消息在下一轮准备完成后，经消息写入步骤发出事件并追加到记录，再参与下一次请求；取不回，就看内层的两个条件：工具继续条件仍在（批次未全部置终止标志）时照样进入下一轮，两个条件都不成立才退出内层。
3. 内层退出后的检查。 先调用 `getFollowUpMessages` 读跟进通道——取回消息则作为待追加消息重进内层，新请求自然产生；跟进也空、而「显式要求继续」仍在——恰好补一轮**不含新输入、仅使用现有上下文的请求**，补完即清；两者都不成立——退出外层，发 `agent_end` 结束。

这段控制流值得用分支实测逐项确认。装置在第一节之上给钩子装配计数器（全部经 `AgentLoopConfig` 公开字段，等价包装不改变被验行为），预排响应按调用次序回放：

```typescript
// 装置节选：计数器装配（替身与循环同第一节；log 为各钩子的计数容器）
const config: AgentLoopConfig = {
  model: createModel(),
  convertToLlm: identityConverter,
  finishTurn: () => {
    log.finishTurn++;
    return log.finishTurn === 1 ? { action: "continue" } : undefined; // 按调用次序回放决策
  },
  getSteeringMessages: () => { log.steering++; return []; },           // 通道空
  getFollowUpMessages: () => { log.followUp++; return []; },
};
```

两个代表性分支的断言（同装置，预排响应与决策不同；firstMessages/secondMessages 为替身收到的两次输入，betweenTurnStarts 为两个 turn_start 之间的事件类型序列）：

```typescript
// 分支一：finishTurn 返回 end（第一轮带工具调用，工具已真实执行）
expect(execCounts["echo"]).toBe(1);    // 第一轮的工具真实执行了
expect(calls.length).toBe(1);          // 没有第二次请求
expect(log.steering).toBe(1);          // 仅运行起点的读取——轮后不再读
expect(log.followUp).toBe(0);          // 跟进通道未被读取
expect(log.prepareNextTurn).toBe(0);   // 轮间准备被跳过
expect(events.slice(-2).map((e) => e.type)).toEqual(["turn_end", "agent_end"]);

// 分支二：finishTurn 第一次 continue、第二次不表态（无工具、两通道全空）
expect(calls.length).toBe(2);          // 恰两次请求：正常轮＋恰一次补发请求
expect(secondMessages.length).toBe(firstMessages.length + 1); // 第二次输入只多出第一轮 assistant
expect(secondMessages.at(-1)?.role).toBe("assistant");
expect(betweenTurnStarts).toEqual(["message_start", "message_end", "turn_end"]); // 无输入入账
expect(log.prepareNextTurn).toBe(1);   // 第二轮迭代开头运行了一次
```

分支一的计数清单把「end 跳过其后全部」落到了具体计数上：轮后读取、跟进读取、轮间准备全部为零。分支二确认了 `continue` 的满足方式：没有工具继续条件、两通道都空时，恰好补一次请求——本次实验里第二轮不再返回 `continue`，也没有更多输入，运行到此为止；一般规则是一次 `continue` 不额外累积请求，后续轮若再返回 `continue`，仍会各自补发。对照组（不表态、通道全空的单轮）计数是：请求 1、起点与轮后引导读取各 1、跟进读取 1——没有继续条件时，一次请求后即结束（官方测试的期望断言为上述各分支提供独立对照，本章未运行测试套件，引用的是其期望值）。

判定序列走完，出口收拢成一张清单（链路级；`agent_end` 的 `messages` 即返回清单）：

| 出口 | 触发 | 事件尾 | `agent_end` |
| --- | --- | --- | --- |
| 自然结束 | 内层条件不成立、退出后检查也无新输入 → `break` | `turn_end` → `agent_end` | 发 |
| 钩子结束 | `finishTurn` 返回 `end` | `turn_end` → `agent_end` | 发（跳过其后全部读取与准备） |
| 错误/中止直接结束 | `stopReason` 为 `error`/`aborted` | `message_end` → `turn_end`（`toolResults` 空）→ `agent_end` | 发（`finishTurn` 决策被忽略） |
| 钩子异常（低层） | turn 级钩子或流函数抛错 | 停在最后入队的事件 | **不发** |

最后一行是低层直用者要特别留意的失败形态，本章实测过它的两种到达方式：turn 级钩子或流函数抛错时，`run` 形态返回的 Promise 以原始错误拒绝，调用方可捕获，事件停在异常发生前最后发出的那个——实测的轮间准备异常在第一轮 `turn_end` 之后抛出，事件就停在该 `turn_end`；异常发生得更早时（如请求前的 `prepareRequest`），本轮 `turn_end` 还未发出，事件停在更早的位置。事件流形态同一异常的后果不同：`agent_end` 永不到来、`await stream.result()` 一直处于 pending，进程还会收到一次未处理的 Promise 拒绝（导出包装对内部 Promise 没有 catch）。`Agent` 类不受此影响（`run` 形态直调加外层捕获，走 `Agent` 层已核验的失败合成）。出口形态的差别一句话：**三类显式结束路径都发 `agent_end`，异常路径不发**——按「等到 `agent_end`」写消费逻辑的低层直用者，在钩子抛错时会永远等下去。

还有一条使用警示：`finishTurn` 无条件返回 `continue` 是无限循环——没有工具继续条件、两通道都空时，每次 `continue` 都补一轮请求，没有上限。结束运行靠钩子在适当的条件下停止返回 `continue`（改不表态，或返回 `end`）；把工具批次的终止标志全部置位并不能结束运行——终止标志只清除「还有工具调用」这个继续条件，只要钩子仍每轮返回 `continue`，判定还会继续补发请求。

一次调用的控制流包含入口准备、每轮的请求与工具、两层判定、四类出口。图 16-3 把判定与出口画成一张决策图，与图 16-1 的判定点对应。

![图 16-3　继续还是结束的判定与出口](https://mmbiz.qpic.cn/mmbiz_jpg/bFooSjc1pDhBicenAlfN5PxOLWUFWNuibrCpiawdgAG2LwU6xm2mf17khnb7ogooY8MZtpNuL0pyRnupiaCk3tzN865StQfLbb6fNKMfDKSS0K8/640?wx_fmt=jpeg&from=appmsg){ loading=lazy }
/// caption
图 16-3　继续还是结束的判定与出口：轮内决策序列（finishTurn 三值、轮后读取）与内层退出后的检查（跟进读取、仅使用现有上下文的补发请求、break）；四类出口的事件尾形态
///

## 6. 链路上的宿主配置点与输入通道

这一节回答宿主提供的代码在链路哪些位置运行、返回值各把执行引向哪里，全链汇总成一张矩阵（位点与各处的影响均为源码核验；单个钩子的契约语义与策略用法不在本章展开）：

| 宿主配置点 | 何时调用 | 返回值如何影响后续执行 | 注意事项 |
| --- | --- | --- | --- |
| `transformContext` / `convertToLlm` | 每次请求，转换序列 | 转换结果作为本次请求的输入；不写回运行记录 | 实现不得抛错 |
| `streamFn` | 每次请求，流式调用 | 供给本次的模型响应 | 须遵守流函数契约 |
| `getApiKey` | 每次请求，转换之后 | 返回值作为本次请求的 API key | 返回空值时使用 `config.apiKey`；契约要求不得抛错或拒绝 |
| `prepareNextTurn` | 轮间（仅非首轮），`turn_start` 前 | 替换 context、追加消息、换 model 与思考级，作用于下一轮 | 可长时间运行；当轮 assistant 响应已入账，改不了 |
| `prepareRequest` | 每次请求前，待追加消息入账之后 | 替换的 context、model、思考级即时用于本次请求 | 没有独立的追加消息返回字段；完成后至本次请求前不再读取引导队列 |
| `finishTurn` | 每轮工具结算后（错误轮也运行） | `end` 结束运行；`continue` 在没有自然下一轮时补一次请求；不表态走正常调度 | 错误轮决策被忽略；无条件 `continue` 是无限循环 |
| `getSteeringMessages` | 三处：运行起点；`prepareNextTurn` 后（条件性）；每轮决策后 | 取回的消息在下一轮消息写入步骤入账 | 契约要求不得抛错；注入与排队语义不在本表范围 |
| `getFollowUpMessages` | 一处：内层退出、运行将停时 | 取回的消息重进内层、产生新一轮请求 | 契约要求不得抛错；无消息时返回 `[]` |
| `beforeToolCall` / `afterToolCall` | 每个工具调用（第 4 节步骤链 ④⑥） | 前者可拦截调用、置终止标志；后者按字段覆盖结果 | 契约与策略语义不在本章范围 |

两条输入通道在不同位置被读取：引导通道三处（起点、轮间准备后、每轮之后），跟进通道一处（内层退出、运行将停时）。循环先保存取回的消息；下一轮准备完成后，消息经第 3 节的消息写入步骤发出事件、追加到记录，再用于模型请求。`Agent` 构造选项里的钩子字段在每次运行起点打包转发，落点就是上表的各位点（转发类选项）。

配置点在链路上的位置，上面的表已经收拢；真实宿主里这些配置由谁设置、一次请求从哪里进入循环，以 pi-web 为例看一遍。**pi-web 的请求怎样进入循环。** 网页消息经路由和转发层到达 `AgentSession.prompt`，也就是 `inner.prompt`。包装层先完成会话级准备，再调用低层 `Agent.prompt`，进入本章的循环。低层调用返回后，`AgentSession` 还可能继续运行或重试，因此一次用户请求可能涉及多次低层调用。工具结果和回复则通过会话事件、宿主转发层和 SSE 返回浏览器。

上表中的 `transformContext` 与 `convertToLlm`，在这条链上由 coding-agent 配置。pi-web 通过会话创建参数选择模型、思考级别和工具范围，不直接配置这两个钩子。应用需要干预运行时，应先判断所使用的是会话接口，还是本章的低层循环接口。

排错时，先按现象确定要检查链路的哪一段：工具层失败（执行计数为零、结果 `isError`）对照第 4 节的六类失败归宿，去对话历史查结果消息；记录时点异常（流式中读到的内容、消息何时出现）对照第 3 节的入账规则；多跑或少跑一轮对照第 5 节的判定序列与出口清单；事件流不终止或结果一直 pending，对照第 5 节末尾的钩子异常出口形态。

本章全篇把事件当链路上的观察位置用——它标记每一步在哪个时点发生。事件发出后如何投递给订阅方、订阅方按什么顺序收到，是事件流自身的保证问题，不在本章范围。

## 7. 实践：一次可运行的工具往返

第一节装置的完整版本是一个能独立启动的程序：直驱低层 `runAgentLoopContinue`，echo 工具真实执行，打印逐事件时间线、转换计数与返回清单。新建一个目录，在其中创建 `tool-loop.mjs` 和 `package.json`，程序离线运行。

`package.json` 声明模块类型与精确依赖：

```json
{
  "name": "tool-loop",
  "private":true,
  "type": "module",
  "dependencies": {
    "@earendil-works/pi-agent-core": "1.0.0",
    "@earendil-works/pi-ai": "1.0.0"
  }
}
```

`tool-loop.mjs` 的第一部分是装置：模型条目、echo 工具（真实执行——校验、执行、结果构造都经过循环的真实代码），以及脚本替身流函数。替身按调用次序回放两轮预排响应：第一轮文本增量加一个 `echo` 工具调用，第二轮纯文本。这两轮响应是脚本预设的——真实模型会读上下文与工具声明后自主决定是否调用工具，本程序核对的是循环的执行顺序：

```typescript
import { runAgentLoopContinue } from "@earendil-works/pi-agent-core";
import { EventStream } from "@earendil-works/pi-ai/compat";

// 模型条目：替身不发起真实请求，条目只需满足 Model 接口的字段形状
const model = {
  id: "faux-mini", name: "faux-mini", api: "openai-responses", provider: "faux",
  baseUrl: "https://faux.invalid/v1", reasoning: false, input: ["text"],
  cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0 },
  contextWindow: 0, maxTokens: 0,
};

const zeroUsage = { input: 0, output: 0, cacheRead: 0, cacheWrite: 0, totalTokens: 0,
  cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0, total: 0 } };

const assistantMessage = (content) => ({
  role: "assistant", content,
  api: "openai-responses", provider: "faux", model: "faux-mini",
  usage: zeroUsage, stopReason: content.some((b) => b.type === "toolCall") ? "toolUse" : "stop",
  timestamp: Date.now(),
});

// echo 工具：把收到的参数原样返回（真实执行）
const echoTool = {
  name: "echo",
  label: "echo",
  description: "echo back the given text",
  parameters: {
    type: "object",
    properties: { text: { type: "string" } },
    required: ["text"],
  },
  execute: async (_toolCallId, args) => {
    return { content: [{ type: "text", text: `echo: ${args.text}` }], details: undefined };
  },
};

// 脚本替身流函数：按调用次序回放两轮预排响应（第一轮 toolCall，第二轮纯文本）
const scriptedReplies = [
  assistantMessage([
    { type: "text", text: "checking" },
    { type: "toolCall", id: "call-1", name: "echo", arguments: { text: "hi" } },
  ]),
  assistantMessage([{ type: "text", text: "all done" }]),
];
let callIndex = 0;
const scriptedStream = () => {
  const reply = scriptedReplies[Math.min(callIndex, scriptedReplies.length - 1)];
  callIndex++;
  const stream = new EventStream(
    (event) => event.type === "done" || event.type === "error",
    (event) => (event.type === "done" ? event.message : event.error),
  );
  queueMicrotask(() => {
    const partial = { ...reply, content: [{ type: "text", text: "" }] };
    stream.push({ type: "start", partial });
    if (reply.content.some((b) => b.type === "text")) {
      const grown = { ...reply, content: [{ type: "text", text: reply.content[0].text }] };
      stream.push({ type: "text_delta", delta: reply.content[0].text, partial: grown });
    }
    stream.push({ type: "done", reason: reply.stopReason, message: reply });
  });
  return stream;
};
```

第二部分发起运行并采集观察：调用者上下文带一条 user 输入与 echo 工具；转换函数包装计数；`emit` 回调在每个事件时点读运行记录长度：

```typescript
// 调用者上下文：一条 user 输入 + echo 工具
const callerMessages = [{ role: "user", content: [{ type: "text", text: "echo hi for me" }], timestamp: 1_000 }];
const context = { messages: callerMessages, tools: [echoTool] };

// 转换观察包装：计数并保留每次转换输出（核对「每轮重新转换」）
let convertCalls = 0;
const convertOutputs = [];
const config = {
  model,
  convertToLlm: (messages) => {
    convertCalls++;
    const output = messages.filter(
      (m) => m.role === "system" || m.role === "user" || m.role === "assistant" || m.role === "toolResult");
    convertOutputs.push(output.map((m) => m.role).join(","));
    return output;
  },
};

// 逐事件时间线：每个事件时点读运行记录长度
const timeline = [];
const emit = (event) => {
  timeline.push(`${event.type}(len=${callerMessages.length})`);
};

// 直驱低层循环（run 形态：回调收事件，返回消息数组的 Promise）
const newMessages = await runAgentLoopContinue(context, config, emit, undefined, scriptedStream);

console.log("[事件时间线]");
timeline.forEach((line, i) => console.log(`  ${String(i).padStart(2)} ${line}`));
console.log("[转换计数]", convertCalls, "次；各次输出角色序列：");
convertOutputs.forEach((o, i) => console.log(`  第 ${i + 1} 次: ${o}`));
console.log("[返回清单 newMessages]", newMessages.map((m) => m.role).join(", "));
const toolResult = newMessages.find((m) => m.role === "toolResult");
console.log("[工具结果]", toolResult?.toolName, "→", toolResult?.content?.[0]?.text, "isError:", toolResult?.isError);
console.log("[运行记录]", callerMessages.map((m) => m.role).join(", "));
```

安装依赖并启动：

```bash
npm install
node tool-loop.mjs
```

输出的核对点对应本章各节：

1. [事件时间线] 18 个事件：工具声明消息事件对发出时记录长度还是 1（声明先发、入账在后）；assistant 的 `message_start` 时长度已变 3（部分消息即入账）、`message_update` 长度不变（原位替换）；工具执行事件对期间长度不变；工具结果消息事件对之后 `turn_end` 时长度变 4（结果已回填）；第二轮至 `agent_end` 长度 5。与第一节观察表逐项对应——第一节装置第一轮含两次增量事件（19 个事件），本程序每轮一次（18 个），结构相同。
2. [转换计数] 2 次，第 1 次输出 `user,system`、第 2 次 `user,system,assistant,toolResult`——每轮请求重新执行转换，输入是当时的完整记录。
3. [返回清单]`system, assistant, toolResult, assistant`——继续入口只含运行新增，工具结果在列；与第一节实测的返回清单一致。
4. [工具结果]`echo → echo: hi`、`isError: false`——工具真实执行的产物。
5. [运行记录]`user, system, assistant, toolResult, assistant`——继续入口直接引用调用者数组，运行中的追加就是调用者数组在增长。

换用真实模型服务时（真实模型条目＋凭据，以 `pi-ai` 的 `streamSimple` 入口构造流函数传入），程序结构与输出核对方式不变；模型是否发起工具调用由模型自主决定——脚本替身的两轮响应是预设的，发起后经过的循环路径与本程序相同。

## 8. 本章小结

本章解决的是一次 `agentLoop` 调用从入口到返回的执行链问题：循环怎样把状态、转换、观察、控制输入、终止五个部件串成一次可追踪的运行。掌握这条链后，你应能把任何一个钩子、事件或记录变化定位到链路的具体一步，解释 agent 多跑一轮或少跑一轮的原因，并知道自己的宿主代码何时运行、能影响什么。

**请求前模型会看到哪些消息。** 运行记录是循环持续写入的工作数组，每次请求把当时的记录经转换链交给流函数，转换返回值不写回记录；响应消息从部分消息开始就已在改记录，不是请求完成后一次性写入。

**工具失败后去哪里读结果。** 六类工具层失败全部转为 `isError` 结果消息写入对话历史，`errorMessage` 里读不到；想让运行在工具失败时结束，在 `finishTurn` 里检查工具结果并返回 `end`——终止标志只影响批次是否触发下一轮，混合批次照常继续，`length` 截断批次整批不执行、留给模型重发。

**哪些条件决定继续还是结束。** 一轮工具结果写入后，循环先看 `finishTurn` 的决策（`end` 立即结束），再看工具批次是否仍要求继续、引导通道是否有新消息；这些都不成立时，读跟进通道，再看本轮 `continue` 决策是否未被满足（此时补一次仅用现有上下文的请求）。三类显式结束路径都发 `agent_end`；turn 级钩子或流函数抛错的低层路径不发——按「等到 `agent_end`」写消费逻辑的低层直用者会永远等下去。
