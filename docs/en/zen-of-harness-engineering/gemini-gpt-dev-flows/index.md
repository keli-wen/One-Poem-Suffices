![zen-of-harness-engineering](./assets/zen-gemini-gpt-quad.png)

# <img src="./assets/cospan-flow-pixel.svg" width="32" height="32" alt=""> Two Daily Dev Flows Built on Gemini and GPT

`READ⏰: 4min`

Here is a quick write-up on the two everyday dev flows I have settled on in `cospan-flow`: `dev-backend` and `dev-misc`. Since I no longer have an active Claude subscription, my daily coding setup has shifted almost entirely to Gemini and GPT, and pairing the two has worked surprisingly well so far.

![dev-backend and dev-misc daily dev flows](./assets/flow-dev-cards.png)

## 1. Why Split Out a Backend-Only `dev-backend` Flow

The reason I designed a separate `dev-backend` flow is straightforward: on backend-heavy tasks, both GPT itself and the `codex` harness run noticeably faster than `agy`, especially when large-scale edits are involved. In a rough side-by-side run on the same large refactor, the `Sol` flow finished in roughly `37min`, while the `Neon` flow took `53min`. Subjectively, GPT also tends to be more thorough on backend details (and a bit more prone to over-engineering, haha).

**One factor is the difference in `built-in tools`.** When reading code, `codex` does not wrap a separate `read_file` tool and simply uses `cat` / `sed` in the shell to inspect the exact slices it needs. By contrast, `agy` defaults to single-file `read_file` (requiring `StartLine` pagination on longer files), and `run_command` truncates output roughly 4x more aggressively than `codex`'s bash tool, so `git diff` or search results frequently spill into a temporary `output.txt` that has to be read back in a second call.

The gap is even clearer when editing files. Earlier versions of `agy`'s `replace_file_content` required explicit line numbers; the newer `edit_file` dropped line numbers, but to keep exact-match replacement unique it still edits one file per call and requires repeating **both the original and updated code along with surrounding context** inside `Target` / `Replacement` (being off by a single space fails the match and forces a retry). By contrast, `codex`'s [`apply_patch`](https://developers.openai.com/api/docs/guides/tools-apply-patch) uses a lightweight diff format co-trained with the model: no JSON escaping, only changed lines, and multiple files updated in a single tool call.

[![Comparison between agy edit_file and codex apply_patch](./assets/edit-vs-patch.png)](./assets/edit-vs-patch.svg)

**The other factor feels like model-family `post-training` habits.** Inspecting trajectories shows that Gemini loves reading lots of surrounding files repeatedly and thinking for long stretches in between (even when calling the Gemini API inside Claude Code). For pure backend work, putting `6.2-Sol` (or `Astra`) in the main coder seat gives cleaner results and better end-to-end speed.

## 2. Flow Control and Repository Priors

Regardless of the task, `simplify` and `review` are two stages I always keep. `simplify` (`4-Neon`) looks for reuse opportunities in the `existing codebase`, redundant logic, and `hardcode`; `review` (`6.2-Sol`) checks for actual bugs and `blocking` issues. Crucially, both stages need strict round caps paired with repo-specific `REVIEW.md` and `SIMPLIFY.md` files. Every codebase has its own priors on what is worth simplifying and what counts as a real issue. Without those priors and round limits, `Sol` / `Astra` can nitpick across multiple rounds and even pull `Neon` off course. (Two field observations: reading several rounds of `Sol` / `Astra` feedback will gradually derail `Neon` too; and without bounded rounds and clear bug severity criteria, `Sol` / `Astra` tends to loop indefinitely and drift from the original goal.)

This part was also inspired by Anthropic's recent write-up on how the Claude Code team approaches internal reviews ([How the Claude Code team does code review](https://claude.dev/blog/solving-code-review-at-anthropic/)). I have been thinking a fair bit about Agent Development Lifecycle (ADLC) lately and plan to expand on that separately later.

## 3. Scoping and Model Complementarity

The extra `scope` stage at the front of `dev-backend` exists specifically for `codex` (GPT). Without a tightly pinned scope up front, `Sol` can either stall without starting or drift into over-engineering; you have to spell out boundaries explicitly. `Neon`, on the other hand, has strong intuition for how to approach a problem, so putting it first to frame the scope for `Sol` helps a lot. The same applies to keeping `Neon` on `simplify`: asking GPT to simplify often backfires because of its over-engineering bias. For frontend or mixed full-stack work, running `dev-misc` (`Neon` coding + `simplify` + `review`) directly is all I need.

As for Claude, I now spend my remaining `Opus` quota inside `agy` very sparingly, mostly reserving it for frontend design polish or second-opinion system design via Context Engineering to stretch each call as far as possible.

Of course, this reflects the current state of models and harnesses. As Anthropic discussed in [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/), generic harness and orchestration layers will likely get thinner over time. For now, though, maintaining a small set of repo-aware personal workflows still pays off handsomely.

![cospan cross-client sidebar task panel](./assets/sidebar-extension.png)

This also puts the `cospan-flow` idea introduced in [cospan: Unified Orchestration Across Coding Agents](../cospan-intro/) into real daily use. The live workflow definitions sit under `.cospan/flows/` in the repository; feedback and ideas are always welcome.

<https://github.com/keli-wen/cospan>
