![zen-of-harness-engineering](./assets/zen-gemini-gpt-quad.png)

# <img src="./assets/cospan-flow-pixel.svg" width="32" height="32" alt=""> Gemini + GPT 主力下的两条日常 Dev Flow

`READ⏰: 4min`

分享下最近在 `cospan-flow` 里沉淀下来、日常主要在用的两个 dev flow：`dev-backend` 和 `dev-misc`～ 主要是现在 Claude 没订阅了，日常写代码基本都切到了 Gemini 和 GPT，目前协作起来体验还行。

![dev-backend 与 dev-misc 两条日常开发流](./assets/flow-dev-cards.png)

## 1. 为什么单独拆出纯后端的 `dev-backend`

之所以单独设计一个纯后端的 `dev-backend`，是因为实际跑下来发现，偏 backend 的任务无论是 GPT 模型本身，还是 `codex` 的 Harness，执行起来都比 `agy` 快不少（尤其涉及大规模 edit 的时候）。之前拿同一个大规模重构任务做过一次粗糙的对比实验，`Sol` flow 大概 `37min` 跑完，而 `Neon` flow 跑了 `53min`。另外体感上 GPT 处理后端细节也会更细致一些（更 over engineering 一些 hhh）。

**一方面是 `built-in tools` 的设计不太一样。** 读代码时，`codex` 没有单独的 `read_file` tool，基本直接在 shell 里用 `cat` / `sed` 按需读对应的代码片段；而 `agy` 默认走单文件的 `read_file`（超长还得传 `StartLine` 分段读），而且 `run_command` 的输出截断比 `codex` 的 bash 更紧（大概差了 4x），跑 `git diff` 或搜索时经常被截断存进临时 `output.txt`，又得回头再读一次。

改文件时差距更明显：`agy` 早期版本的 `replace_file_content` 还要强制传行号，新版 `edit_file` 虽然去掉了行号，但为了保证精确字符串匹配唯一，一次只能改一个文件，还得把**原代码和新代码连同前后上下文完整**放进 `Target` / `Replacement` 里（缩进差一个空格就会匹配失败重来）；而 `codex` 的 [`apply_patch`](https://developers.openai.com/api/docs/guides/tools-apply-patch) 用的是专门和模型一起训过的轻量 diff 格式，不用做 JSON 转义，只写改动部分就行，一次调用还能同时改多个文件（在大规模编辑时快得多）。

[![agy edit_file 与 codex apply_patch 对比](./assets/edit-vs-patch.png)](./assets/edit-vs-patch.svg)

**另一方面感觉是 model family `post-training` 的习惯。** 如果分析 trajectory 会发现 Gemini 特别喜欢反复 read 很多周边文件，中间还会思考很久（即使在 Claude Code 中用 Gemini API 也一样）。所以纯后端任务直接用 `6.2-Sol`（或 `Astra`）做主力 coder 效果会好一些，整体效率也更高。

## 2. 流程控制与边界先验

流程控制上，`simplify` 和 `review` 是任何情况下我都会保留的必要环节：`simplify`（`4-Neon`）主要做简化，看能不能 reuse `existing codebase`、有没有冗余逻辑或 `hardcode`；`review`（`6.2-Sol`）主要查有没有写错和 `blocking` 问题。但是一定要限制轮数，并且配合 `REVIEW.md` 和 `SIMPLIFY.md`，不同项目对于什么可以简化、什么问题值得被抛出是有“先验”的，必要的先验可以避免 `Sol` / `Astra` 鸡蛋里挑骨头一样 review 多轮，乃至带偏 `Neon`。（两个发现：读了几轮 `Sol` / `Astra` 的反馈，会把 `Neon` 也带偏；如果不限制轮数、也不定义什么 bug 值得被提出，`Sol` / `Astra` 大概率会陷入循环，一直提问题并且带偏原始目标）

这一块我也是 inspired by Anthropic 最近分享 Claude Code 团队内部怎么做 Code Review 的博客（[How the Claude Code team does code review](https://claude.dev/blog/solving-code-review-at-anthropic/)），正好最近关于 Agent Development Lifecycle（ADLC）有过一些思考，之后可以基于这篇单独展开。

## 3. Scope 划分与模型互补

`dev-backend` 最前面多出来的 `scope` stage 才是专门给 `codex`（GPT）设计的。`Sol` 如果不提前把 scope 定好，有时候会不知道怎么做（死活不开始），或者容易 over-engineering，一定要说得很明确；刚好 `Neon` 对怎么解决问题这一块的直觉很棒，放在前面先帮 `Sol` 把 scope 划清楚挺有帮助的（包括前面的 `simplify` 用 `Neon` 也是同理，如果让 GPT 去 `simplify`，由于它 `over-engineering` 的倾向，效果其实不佳）。带点前端或者前后端混合的任务，直接跑 `dev-misc`（`Neon` 直接写 + `simplify` + `review`）就好了。

至于 Claude，现在只能很谨慎地用一点 `agy` 里的 `Opus` 额度，一般留给必要的前端设计，或者做 System Design 时请求它给一些补充（通过 Context Engineering 尽量最大化利用 `agy` `Opus` 的额度）。

当然这也只是针对目前模型状态的实践。就像 Anthropic 最近在 [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/) 里聊到的，未来通用 harness 或 orchestration 这一层可能会越来越薄；不过至少在当下，结合特定 repo 做一点自己的个人编排，感觉还是挺有价值的。

![cospan 跨客户端侧边栏任务面板](./assets/sidebar-extension.png)

也算把之前在[《cospan: 跨 Coding Agent 的统一编排》](../cospan-intro/)里提到的 `cospan-flow` 落地跑通了，具体工作流定义都在仓库的 `.cospan/flows/` 目录下，欢迎大家交流指正～

<https://github.com/keli-wen/cospan>
