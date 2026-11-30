![zen-of-harness-engineering](./assets/zen-of-harness-engineering.png)

# <img src="./assets/cospan-pixel.svg" width="32" height="32" alt=""> cospan: 跨 Coding Agent 的统一编排

`READ⏰: 12min`

最近开源了一个跨 Coding Agent 的异步编排适配层 `cospan`，把 **Antigravity (`agy`)**、**Codex**、**Claude Code** 和 **DeepSeek Harness (`dsh`)** 连接起来，让不同客户端里的 Agent 可以在后台互相调度。

<https://github.com/keli-wen/cospan>

[![Cospan 连接 Antigravity、Codex、Claude Code 与 DeepSeek Harness](./assets/design.png)](./assets/design.svg)

*cospan 整体架构：通过统一的后台异步协议连接四个原生 Coding Agent 客户端*

为什么会想做这个工具？主要来自我最近在日常开发中实践 **Multi-Agent Orchestration（多智能体编排）** 时遇到的两个问题：

1. **希望在主力客户端里直接复用手头的其他订阅与各家模型的优势**：我平时主力使用自家的 `agy`（目前还有不少粗糙的地方，不过内部迭代很快），同时手头也有 Codex 和 Claude 的订阅。日常写完代码，我很希望直接在 `agy` 里让 Codex 做一轮 Code Review（比如 `Sol` 虽然推理偏慢，但排查边界问题很细致），或者把前端界面交给 Claude 调整；甚至有时候在 `agy` 内部，想让 Flash 档位的 `Hydrogen` 直接调用 `Carbon` 也无法实现，因为内置的 subagent 只开放了 `flash`、`pro` 等抽象档位（tier），不支持直接指定具体模型与思考强度（比如当时实测发现，`pro` 档位实际指向的是 `Hydrogen-Extra`，调不到 `Carbon`）。
2. **跨客户端的多智能体编排，更多只能靠人工复制 handoff prompt**：不同模型在各自的原生 Harness 下各有擅长的场景。以前想把它们组合进同一个工作流，只能同时开几个窗口来回粘贴 handoff prompt，不仅容易打断思路，上下文也很难维护。

下面是一段 Gemini Carbon 生成的 Demo 视频：

<video controls preload="metadata" poster="./assets/cover-v2-3x4-zh.png" style="width:100%;max-width:440px;display:block;margin:1.6em auto;border-radius:12px;">
  <source src="https://github.com/user-attachments/assets/43384bfd-ca36-4d6b-9074-84ca5257cc20" type="video/mp4" />
</video>

接入插件后，日常使用时不需要离开当前终端或 IDE，也不必手写底层命令，直接在对话里通过 `/cospan-<harness>`（Claude Code 中为 `/cospan:<harness>`，Codex 中为 `$cospan:<harness>`）点名目标客户端、模型与任务即可：

```text
/cospan-codex 用 sol（high effort）review 一下 src/webhook/ 的改动，重点排查边界情况与并发问题。
```

收到指令后，当前的 Host Agent 会自动整理必要的上下文、在后台启动对应的原生 CLI（`send`）、非阻塞地等待结果返回（`wait`），需要追问或继续修改时也会直接恢复同一段会话（`continue`）。

## 1. 为什么编排的最小单位是 Model × Harness

想让多个模型协同完成任务，直觉上很容易想到另一条路径：把各家模型的 API 接进同一个 Harness 里（例如 Cursor），直接调度底层的 `Model`。`cospan` 选择把完整的 **`Model × Harness`**（模型连同它的 Harness）作为编排的最小单位，更多是出于我个人的偏好。我很喜欢的一条 [Anthropic 工程准则](https://www.anthropic.com/company)：

!!! quote "Do the simple thing that works."

    **如果一辆自行车足以解决问题，我们就不必发明宇宙飞船。**（*"We don't invent a spaceship if all we need is a bicycle."*）

从这个视角看，直接编排现成的 `Model × Harness` 有两层很实际的好处：

第一，**省去了自己提供并维护一套中心化 Harness 的成本**。如果选择在底层直接调度不同厂商的裸 `Model`，就意味着我们必须在中间层自己搭建一套通用的中心化 Harness，把文件读写、编辑匹配、Shell 沙箱、权限控制乃至上下文压缩全部重新实现并长期维护（Agent Loops，而且有 Pi Agent 珠玉在前）。相比之下，把各家已经打磨成熟的 `Model × Harness` 作为整体，通过本地官方 CLI 直接调用，结构上要简单得多。并且，Skills 加 Shell 可以无缝地兼容任何 Agents，你可以把任何喜欢的 Harness 作为中心工作台。

第二，**顺应各家官方的演进方向，遇到的问题最容易被官方迭代解决**。一方面，主流的 Coding Agent CLI 本身都在逐步完善非交互式的无头（headless）调用范式；另一方面，正如之前在[《agy-staff bench v1》](../agy-staff-bench-v1/)中观察到的，前沿模型在自家协同设计的原生 Harness 下表现往往更稳定，还能直接复用不同客户端独有的原生能力（例如在 Claude Code 里调用 Codex 的 `Terra` 打开真实浏览器测试本地页面交互，或者让 `agy` 直接分析报错录屏视频与音频）。即使某个客户端当前还有一些细节问题，往往也会随着官方版本的日常迭代自然修复，不需要我们在中间层额外维护适配逻辑。

![从人工传话到让 Agent 在后台按需调度其他原生客户端](./assets/why.png)

*从人在多个窗口间充当路由器（左），转向由当前主力客户端里的 Host Agent 按需调度同伴（右）*

如上图所示，在产品形态上我也希望保持克制：不另起一个中心化的新工作台让用户切换过去操作，而是把 `cospan` 做成一层轻量的去中心化插件，接入你原本就在使用的主力客户端。真正发起编排的主体主要是当前对话中的 **Host Agent**（用户也可以显式指定），让它在需要时直接在后台派发任务并回收结果。

## 2. 异步委派与渐进式披露

既然调用的是外部 CLI 进程而非宿主内置的原生工具，接下来的问题就是：如何设计这套工具接口，才能让跨客户端编排的体验接近原生 subagent？（等价于设计一套 Agent Native Async Tools）

我对编排（orchestration）最基础的理解，其实是想象**一个团队平时是如何配合做事的**（比较粗糙的一点想法）：在把任务边界拆分清楚之后，协作的核心动作主要是**派发任务**与**验收结果**。当你把一项具体工作交给队友推进时，并不需要对方实时汇报翻看每个文件、每个 Tool Call 的中间细节；大多数时候，我们只需要在对方完成后验收交付结果与一份简短的 report，同时在耗时超出预期或遇到疑问时，能够随时询问当前的进度。

将这个协作过程映射到 Agent Tools 的设计上（此前在[《agy-staff 迭代随笔》](../agy-staff-iteration/)中也做过初步探索），对应的恰好是两条原则：**异步委派（Async Delegation）** 与 **渐进式披露（Progressive Disclosure）**。

[![cospan 后台异步委派与渐进式披露流程](./assets/cospan-integration.png)](./assets/cospan-integration.svg)

*后台任务的生命周期：Host Agent 派发任务后保持非阻塞，按需读取受限快照，最终回收干净的交付摘要与变更*

围绕这两条原则，`cospan` 将跨客户端调用的生命周期收敛为几个基础动作：

- **后台派发与结果验收（`send` / `wait`）**：主 Agent 整理好任务上下文后，通过 `send` 把子任务放到后台独立进程中执行，当前主对话不会被阻塞，可以继续推进本地修改或并行派发多个子任务。需要回收结果时，再通过 `wait` 取回最终的结论报告与工作区变更摘要；子任务完整的 trajectory 则保存在仓库目录外的 `~/.cospan/trajectories/` 中。（这里的难点是不同的 Harness 对后台长程任务支持的程度不同，所以需要做专门的优化）
- **延续原会话（`continue`）**：验收后如果主 Agent 发现某个边界条件仍需确认，或者希望对方顺着 review 结论继续完成修复，直接对同一任务调用 `continue` 即可恢复对应的原生会话，复用此前已经建立的代码上下文与 Prompt Cache。
- **按需查看进度（`observe`）**：正如我在[《为什么 Codex 总在自动压缩？》](../why-codex-compacts/)中分析过的，引入子智能体的一大目的在于隔离探索过程中的上下文噪音；如果主 Agent 在等待期间频繁读取子进程的大量输出，反而会把探索噪音重新带回主上下文。因此在 `cospan` 的 Skill 引导中，默认策略是先等待任务完成；仅当单次等待到期而任务仍在运行，或用户主动询问进展时，主 Agent 才会调用 `observe` 读取一份有限（`<= 8 KiB`）的近期 Agent 活动快照，用来判断接下来是继续等待、调整指令还是终止任务。

<div align="center">
  <img src="./assets/sidebar-extension.png" width="420" alt="Antigravity (agy) 与 DeepSeek Harness (dsh) 中的 Cospan 统一侧边栏面板截图" />
</div>

*在 `agy` 与 `dsh` 侧边栏中统一汇总四个客户端及不同 Git worktree（`wt:*`）下的后台任务进展*

另外，当多个后台任务并行执行时，我们有时也想直接看一眼整体状态，不必专门发消息去问主 Agent。如果平时使用 `agy` 或 `dsh`，安装插件后侧边栏会提供一个统一的任务面板，把四个客户端正在运行的任务、问答摘要以及同一仓库不同 Git worktree 下的关联任务汇总在一起。越来越觉得 `dsh` 的 plugin 设计哲学对于 Agent Harness 来说非常有价值。

## 3. 实际协作场景与边界

日常开发里，不需要记忆复杂的命令行参数，直接在对话中指定目标模型（如 `sol`、`astra`、`terra`、`carbon`、`neon`、`opus`、`v4.1-flash`）与思考强度（`effort`）即可。这里分享几个我高频使用的协作方式：

**1. 跨模型家族的独立审查（调用 Sol / Astra 把关）**

在 `agy`（或 Claude Code）中完成方案起草或代码修改后，如果继续让同一个模型自己检查自己的改动，往往容易顺着原有的推理路径漏掉 bug。借助 `cospan`，我在 `agy` 里用 `Carbon` 起草完方案后，会让 `Astra` 基于最佳实践给建议；写完代码后则交由 review 很细致的 `GPT-6.2 Sol` 做独立 Code Review。涉及复杂任务时，还可以顺手拆给多个后台 `Sol` 并行审查：

![Gemini 4 Carbon 使用 2 个并行 GPT-6.2-Sol 在后台同时审查 webhook/ 与 retry/](./assets/cuj-carbon-sol.svg)

*在 `agy` 主会话中直接调用后台的 `GPT-6.2-Sol` 做跨模型独立审查，本地开发与测试不受阻塞*

**2. 跨生态复用原生能力与模型优势**

当主力留在 Claude Code 编写前端组件与单元测试时，如果涉及移动端窄屏下的布局遮挡或多步交互状态，仅靠静态读代码往往很难提前发现。这时可以直接把“打开本地应用、在 `375px` 视口下完整测试优惠券结账流程”委派给支持原生 Computer Use 的 Codex `Terra`：

<div align="center">
  <img src="./assets/cuj-claude-terra-preview.png" width="560" alt="在 Claude Code 中调用 Codex Terra 打开 375px 手机浏览器自动验证页面遮挡问题" />
</div>

*主线留在 `Claude Code` 修改代码，调用 `Codex Terra` 打开 `375px` 真实浏览器捕获底部按钮遮挡问题*

这也是我目前用得最多的一类跨端互补：比如目前 `agy` 只支持 Web 端的 Computer Use，遇到需要完整桌面端 **Computer Use** 去准备页面环境、模拟操作或获取数据的场景，我都会直接交给 Codex 的 `Terra`；需要生成配图时，也可以直接调 Codex 使用 `GPT Image`（目前成图效果依然明显好于 Nano Banana）。反过来，在 Codex 或其他客户端里也很适合反向调用 `agy`：因为 `agy` 自己带有 `Opus` 额度，可以让当前的 Host 模型先把所有必要信息全部准备好，再通过 `cospan` 直接调度 `agy` 里的 `Opus` 给出回复或方案，这样非常节省额度，也能很好地利用 `Opus` 模型的审美。

**3. 多模型接力的研发流水线**

面对规模较大的特性开发或实验探索，我目前常用的一套流程是：先让 `Carbon` 与 `Astra` 共同梳理需求并敲定具体的 spec，接着并行启动多个 `Hydrogen` 分别跑实验或完成代码实现，汇总后交给独立的 `Sol` 做最终 Code Review，最后再把 `Sol` 发现的问题交回 `Hydrogen` 修复收尾：

![Carbon 作为主控与 Astra 敲定方案，派 Hydrogen ×N 并行做实验，经 Sol 审查后由 Hydrogen 完成最后一轮修改](./assets/cuj-research-pipeline.svg)

*按各阶段模型优势组合 `Carbon`、`Astra`、`Hydrogen` 与 `Sol` 的多步协作链路*

实际跑通这类多阶段编排之后也能明显体会到，它其实已经超出了单次点对点工具调用的范畴，本质上是一条**跨 Harness 的固定 Workflow**。

**何时需要（以及何时不必）跨客户端编排？**

结合日常的使用经验，真正需要引入跨客户端编排的主要是两类场景：

1. **利用多模型与多订阅做负载均衡**：把高噪音的仓库探索、批量实验或耗时任务分摊到不同的订阅配额与更高吞吐的模型上，同时将中间探索过程隔离在主窗口之外（例如我会先让 `Neon` 做信息收集，再让 `agy` 中的 `Opus` 做 design，这样可以高效地利用 `Opus` 的审美能力）。
2. **借用其他模型家族的特定能力与生态位**：需要其他模型家族提供脱离原上下文的独立审查视角（如 `Sol`、`Astra`），或者需要使用其他客户端独有的原生功能。

回到前面提到的 *"Do the simple thing that works"* 以及我在[《Thinking in Context：何时需要多智能体》](../../thinking-in-context/when-multi-agent/)中讨论过的**上下文耦合度**原则：跨进程启动外部 CLI 与传递 handoff prompt 本身带有固定的延迟和上下文损耗。如果只是一个当前模型 **one-shot** 就能直接解决的任务，或者每一步修改都高度依赖前一步即时反馈的单点高耦合改动，直接留在当前会话里完成依然最简单高效（这也与[《agy-staff bench v1》](../agy-staff-bench-v1/)在单点代码修复任务上的评测结论一致）。

## 思考与下一步

在日常开发里重度使用 `cospan` 一段时间后，结合我之前对 Long-Horizon Tasks 的探索，我对多智能体编排的边界有了更具体的认识。

接下来我考虑重点推进的方向，是**从纯 prompt 的编排转向基于代码的可编程工作流（`cospan-flow`）**。在此之前，我一度很推崇通过编写复杂的 Long-Horizon Skills 去驱动长达几小时甚至过夜的长程任务；但反复实践下来发现，单靠自然语言 Skills 驱动长链路时，**流程可靠性**与**结果可靠性**都很难保证：一方面随着上下文不断拉长，模型很容易遗忘前置约束或跳过关键步骤；另一方面，当执行与验收判断都留在同一个长会话内部时，遇到阻碍很容易出现类似 **Reward Hacking** 的现象，比如绕开耗时的真实验证直接汇报任务已完成，最后跑了几个小时往往只是白白浪费 Token。

归根结底，Agent 时代不只是对结果有要求，对可用性与可靠性的要求更高，其中包括人对关键节点的掌控感。在大多数研发场景下，我们其实很清楚正确的流程应该怎么走（例如先互审对齐 Plan、再并行实现、随后由独立会话 review 并收敛修复）。既然流程是确定的，与其靠长段 prompt 反复叮嘱，不如像工具调用走向 **Code Mode** 一样，直接用几行确定性的代码把编排设计确定下来。目前各家官方的 Workflows 都局限在单一 Harness 内部，在 `cospan` 之上构建跨生态的可编程工作流 **`cospan-flow`**，就是接下来最自然的一步。

此外在使用过程中还有一个很明显的感受：Agent 时代，一天下来很容易同时开十几个会话，此时**人自己的注意力预算**（带宽）最先不够（离开工位两小时再回来，光想起不同任务做了什么、停在哪都需要大量精力）。围绕这个问题，我最近也开源了一个用来跨客户端梳理并行会话脉络与时间投入的工具 **Planar**，等积累更多使用体验后再单独写文章分享：

<https://github.com/keli-wen/planar>

目前 `cospan` 刚迭代至 `v0.1.3`，仍在持续完善中，欢迎大家试用与交流指正～

## Appendix：与常见邻近方案的对比

项目发布到社区后，常有人问它和某某开源方案有什么区别，这里挑选目前关注度较高的几类代表性项目集中对比如下：

| 方案类别 | 代表项目 | 核心做法与侧重点 | 与 `cospan` 的主要区别 |
| :--- | :--- | :--- | :--- |
| **中心化 Agent 控制面 / 多端工作台** | [Orca](https://github.com/stablyai/orca)、[T3 Code](https://github.com/pingdotgg/t3code)、[Multica](https://github.com/multica-ai/multica)、[Superset](https://github.com/superset-sh/superset) / [Herdr](https://github.com/herdrdev/herdr) | 提供独立的桌面端 ADE、Web 任务看板或专用终端环境，将本地的 Claude Code、Codex 等托管进统一的 Git worktree 工作区与多端审批界面中 | **谁在编排、主入口在哪**：这类方案大多构建了一个**中心化工作台**，主要由**人在新界面中**创建会话、分配任务与切换分支（即使内置了 coordinator 模式，也运行在其自有客户端内）；`cospan` 不接管外层界面、不要求离开原有的主力客户端，作为去中心化插件由当前会话中的 **Host Agent** 按需调用 |
| **CLI 反代与模型路由网关** | [CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI)、[claude-code-router](https://github.com/musistudio/claude-code-router) | 将客户端凭证或上游接口封装为兼容的 API 端点，让用户在同一个客户端外壳内替换底层模型 | 反代将模型从其原生 Harness 中剥离出来，容易遇到工具调用不兼容、提示词缓存失效或账号风控，也无法使用目标客户端独有的原生能力（如 `Terra` 的浏览器控制）；`cospan` 直接在本地调用官方原生 Headless CLI，调度的始终是完整的 `Model × Harness` |
| **单向员工插件（前作）** | [agy-staff](https://github.com/keli-wen/agy-staff) | 将 `agy` 封装为 Claude Code 与 Codex 的后台快速员工，内置 `research` / `review` / `implement` 等预设模式 | `cospan` 沿用了 `agy-staff` 验证过的后台异步与渐进式披露机制，去掉了固定的角色模板，扩展为四个客户端之间对等互调的通用协议，并补齐了多任务批量 `WaitAll` 与跨 worktree 侧边栏面板 |

简单来说，如果你需要的是一个统一管理并行工作区与多端远程审批的**新桌面客户端或团队看板**，`Orca`、`T3 Code` 或 `Multica` 会更合适；如果你更习惯留在日常使用的主力 CLI / IDE 中，希望**由当前对话里的 Agent 按需调度其他原生客户端协同完成任务**，`cospan` 针对的就是这一类需求。往后看，随着 **`cospan-flow`** 的推出，它还能在保持轻量去中心化形态的同时，用几行确定性的代码把不同生态的 `Model × Harness` 编排成可复用的跨客户端工作流，这也是它相比单一宿主内置 Workflow 或纯人工看板比较独特的一点优势。

## References

- [cospan GitHub 仓库](https://github.com/keli-wen/cospan) · 源码、支持客户端矩阵与发布记录
- [agy-staff: 让 Gemini 成为 Codex / Claude Code 的员工](../agy-staff/) · 前身插件的最初动机
- [Harness 优化实践：Agent 工具优化｜agy-staff 迭代随笔](../agy-staff-iteration/) · 后台异步等待、`observe` 快照与渐进式披露的演进过程
- [agy-staff bench v1: Agent Orchestration 与 Harness 评测分析](../agy-staff-bench-v1/) · `Model × Harness` 耦合效应、异步唤醒差异与任务图结构实验
- [为什么 Codex 总在自动压缩？](../why-codex-compacts/) · 上下文截断与子智能体探索隔离实测
- [Thinking in Context：何时需要多智能体](../../thinking-in-context/when-multi-agent/) · 以上下文耦合度判断何时拆分多智能体
- [Just-in-Time Context，一篇就够了](../../one-poem-suffices/just-in-time-context/) · 按需获取上下文与 *Do the simple thing that works*
- [Anthropic: Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) · Workflows 与 Agents 的控制流区分，从最简方案出发
