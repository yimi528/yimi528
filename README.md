# Hi, I’m yimi528 🎙️

I build **real-time voice agents** and **coding agents**. I’m especially interested in **agent evaluation**. My research is in **computational chemistry**, where I use molecular simulations to study gas separation.

🦋 I’m an **INFP** who builds things that talk. I spend a surprising amount of time thinking about when they should stay quiet.

**[I’m looking for collaborators](https://github.com/yimi528/yimi528/issues/new)** to build a small, open set of tests for voice-controlled coding agents. Here’s the first one I’d try.

> “Stop reading the logs. Keep the tests running. Only tell me if something fails.”

I’d measure how fast the audio stops, check that the original test run finishes without a restart, and listen for a failure report. On a clean run, silence is the right answer.

## Open source & research

### Voice Agents · Real-time audio and tool use

In **[Qwen Audio Agent](https://github.com/QwenAudio/qwen-audio-agent)**, I fixed a bug where a tool finished its job and the voice agent went silent. One culprit was a message ID longer than 32 characters. [The fix and regression tests →](https://github.com/QwenAudio/qwen-audio-agent/pull/593)

I also moved browser microphone capture to [AudioWorklet](https://github.com/QwenAudio/qwen-audio-agent/pull/407) and added [WebSocket backpressure](https://github.com/QwenAudio/qwen-audio-agent/pull/406) to keep stale audio from piling up on slow connections.

In **[Animus](https://github.com/yyywaa/Animus)**, I implemented [continuous voice conversation on Android](https://github.com/yyywaa/Animus/pull/25) and wrote a [full-duplex design proposal](https://github.com/yyywaa/Animus/pull/29) that separates interrupting speech from cancelling a task.

### Coding Agents · Execution and recovery

I built **[CodeNode](https://github.com/yimi528/CodeNode)**, a desktop workbench for tracing tool calls, reviewing patches, and resuming interrupted runs. Here’s a [recovery problem](https://github.com/yimi528/CodeNode/blob/main/docs/run-recovery.md) I keep coming back to. If the connection drops after a file is written but before the agent gets confirmation, how does it know what to retry?

### Agent Evaluation · Graders and failure analysis

[32 of 33 trials passed](https://github.com/yimi528/CodeNode#agent-evaluation) in one CodeNode evaluation. Then a review caught the grader accepting a wrong word count. That’s why I like digging into the traces behind a score. **Which wrong answers would still pass this test?**

### Computational Chemistry · Gas adsorption and materials screening

I screen **metal–organic frameworks (MOFs)** for gas separation. I’m looking for materials that capture plenty of CO₂ and very little of the gas we want to keep. With a limited simulation budget, **which materials should we test first?**

What does that have to do with agent evaluation? A simulation can finish successfully even when the molecular geometry is wrong. I built **[RASPA-Skill](https://github.com/yimi528/RASPA-Skill)** to help agents check simulation inputs and verify which conditions RASPA3 actually used.

## Let’s collaborate

I’d love to work with people building speech interfaces, agent runtimes, or evals. Bring a tricky interaction. I’ll help turn it into a reproducible test with a trace we can both inspect.

Into molecular simulation or scientific software? [Join the RASPA-Skill discussion](https://github.com/yimi528/RASPA-Skill/discussions/12). We can test the checks on synthetic examples without a cluster.

**[Say hi in an issue →](https://github.com/yimi528/yimi528/issues/new)** A two-line example is plenty. What did you say, and what did you wish the agent had done? English or Chinese is welcome.

<details>
<summary><b>中文介绍 · 语音 Agent、编程 Agent、评测与计算化学</b></summary>

## 你好，我是 yimi528 🎙️

我主要做 **实时语音 Agent**，也做 **Coding Agent**，尤其关注 **Agent 评测**。我的科研方向是 **计算化学**，用分子模拟研究气体分离。

🦋 我是个 **INFP**。说来也巧，明明在教 Agent 说话，我却花了好多时间琢磨它什么时候该安静。

**[想找人一起做一组开源评测](https://github.com/yimi528/yimi528/issues/new)**，看看用语音指挥编程 Agent 时，它能不能听懂这样一句话。

> 「别念日志了，测试继续跑，失败了再告诉我。」

这里有三个可以分别验证的问题。用户打断后，多久能停止播报？原来那轮测试能否继续跑完，且只跑一次？最后，Agent 该报错时会不会沉默，该安静时会不会插话？

### Voice Agent · 实时音频与工具调用

在 **[Qwen Audio Agent](https://github.com/QwenAudio/qwen-audio-agent)**，我修过一个挺有意思的 bug。工具干完活了，语音 Agent 却一声不吭。原因之一是消息 ID 超过了 32 个字符。[修复过程和回归测试 →](https://github.com/QwenAudio/qwen-audio-agent/pull/593)

我还把浏览器麦克风采集迁到了 [AudioWorklet](https://github.com/QwenAudio/qwen-audio-agent/pull/407)，给实时音频传输加上了 [WebSocket 背压控制](https://github.com/QwenAudio/qwen-audio-agent/pull/406)，避免网络拥堵时旧音频越积越多。

在 **[Animus](https://github.com/yyywaa/Animus)**，我实现了 [Android 端连续语音对话](https://github.com/yyywaa/Animus/pull/25)，也写了一份[全双工交互设计提案](https://github.com/yyywaa/Animus/pull/29)，把打断播报和取消任务分开处理。

### Coding Agent · 任务执行与中断恢复

我做了 **[CodeNode](https://github.com/yimi528/CodeNode)**，一个可以追踪工具调用、审查代码改动、恢复中断任务的桌面工作台。做[中断恢复](https://github.com/yimi528/CodeNode/blob/main/docs/run-recovery.md)时，我常琢磨一个问题。如果文件刚写完，确认消息还没送到就断线了，重连之后，Agent 怎么知道这一步该不该重做？

### Agent Evaluation · 评分器与失败分析

CodeNode 有一次评测，[33 次试验里有 32 次通过了当时的检查](https://github.com/yimi528/CodeNode#agent-evaluation)。复核时却发现，单词数明明数错了，评分器也给了通过。我喜欢顺着执行轨迹往回查。**还有哪些错误答案，也能过这道题？**

### 计算化学 · 气体吸附与材料筛选

我用分子模拟筛选 **金属有机框架材料（MOF）**。理想的材料能大量吸附 CO₂，同时尽量少吸附混合气中需要保留的组分。**计算资源有限时，该优先模拟哪些材料？**

这和 Agent 评测有什么关系？哪怕分子的几何参数填错了，模拟也可能正常跑完。我做了 **[RASPA-Skill](https://github.com/yimi528/RASPA-Skill)**，让 Agent 在模拟前检查输入，跑完后再从 RASPA3 的输出里核对实际计算条件。

### 一起合作

如果你在做实时语音、Agent 运行时或评测，我很想和你一起把一次不太顺利的对话变成可复现的测试，再对着执行记录找出问题。

如果你做分子模拟或科学计算软件，欢迎来 [RASPA-Skill 讨论区](https://github.com/yimi528/RASPA-Skill/discussions/12) 一起设计检查用例。用合成数据就能开始，不需要超算账号。

**[来开个 Issue 打声招呼吧 →](https://github.com/yimi528/yimi528/issues/new)** 两句话就够了。你当时说了什么？你希望它怎么做？中英文都可以。

</details>
