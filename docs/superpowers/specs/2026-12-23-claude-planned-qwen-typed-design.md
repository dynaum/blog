# Design: Claude planned it, Qwen typed it

Date: 2026-12-23
Slug: `2026-12-23-claude-planned-qwen-typed`
Status: awaiting approval

## One-sentence pitch

A release shipped overnight on a fanless MacBook Air with the frontier model
planning, judging and writing the hidden tests, and a 35B open-weight model
writing every line of source and test code, which moves the line between the
two tiers from clerical work to production code.

## Why now

Two posts set this up and neither finishes it. "The Frontier Model Is
Overqualified" (June) drew the tier line at clerical work: summaries, tags,
routing. "Full Speed Lasts 1.2 Minutes" (three days ago) measured what a local
model cannot do on this machine. agdog 0.6.0 is the first thing that crosses
both: the cheap tier wrote code that shipped in a public release.

## Goals

- Argue one thing: use the latest model for reasoning, delegate the typing to
  an open-weight model.
- Show the structure that makes it work, concretely enough to copy: a
  contract, one small task per file, hidden judge tests, commit each step.
- Give the real numbers from the run, including the parts that went badly.
- Name the dividing line: not task size, but whether a contract and a judge
  exist.

## Non-goals

The load-bearing section.

- **Not a full Splash or pi install guide.** Revised 2026-12-23 after Elber
  asked for repeatable examples: the post now carries the minimum commands a
  reader needs to run the pattern (brew install and serve, npm install, the
  provider block, one delegate command). It still does not cover model
  downloads, troubleshooting, or alternative engines.
- **Not a benchmark post.** The Dec 20 post did the measurements. Use only the
  numbers this argument needs.
- **Not an "army of agents" post.** Parallel workers failed here. Say so.
- **No claim that local models replace frontier models.** The opposite: the
  run depended on the expensive model doing the thinking.
- **No cost-per-dollar comparison.** Nothing measured the alternative, so no
  savings figure gets invented.
- **No employer name.**
- **Nothing from the private plan file** (`docs/local-llm-spec.txt`, kept out
  of git because it describes personal workflow), no Obsidian, no key names.
- **No "AI wrote my app" framing.** A human and a frontier model wrote the
  plan, the contract and the tests, and that was most of the thinking.

## Angle

The structure picked: **the line moved.**

Open on the bug only the orchestrator caught, because it is the cleanest proof
that the two tiers do different jobs. Seven idle Claude Code sessions showed as
working. 94 unit tests passed. The code was right and the assumption behind it
was wrong: Claude Code rewrites metadata lines in idle transcripts every 30 to
60 seconds, so file modification time says "working" while the newest real
entry is days old. No worker could have found that. It took running the thing
and knowing what to look at.

Then the reveal: the workers wrote every line of the code that bug lived in,
and they were a 35B open-weight model on a laptop with no fan.

## Proposed structure (~900-1000 words)

1. **Hook.** The seven idle sessions that reported as working, and the test
   suite that was happy about it.
2. **What shipped.** agdog 0.6.0. 12 task files, 11 features plus a CI fix,
   all passed on the first attempt, 81 worker-minutes, about 1h45 wall clock.
   94 tests, 0 clippy warnings, 18 hidden judge tests. Zero lines of `src/`
   from the expensive model, which ran `cargo fmt` on two diffs and nothing
   else.
3. **The split.** What each tier is actually good at. The frontier model
   decides, the local model types. Link the June post: the old line was
   clerical work, and it moved.
4. **Why the local model could be trusted with it.** The contract. `CONTRACT.md`
   fixes names, signatures and types before anyone writes code. `AGENTS.md`
   fixes the rules. Each task file names the role, the exact files to edit, the
   files to read, the data quirks already found, and one check command. The
   worker never decides anything. Short quoted excerpt from a real task file.
5. **The judge.** `tasks/judge/`, 18 tests the workers never see, held outside
   their worktrees. Plus `cargo test`, clippy, fmt, a diff read, and a live
   check on the real machine. A worker reporting success counts for nothing.
   Link "Did It Actually Work?".
6. **The speed that made it practical.** Qwen4-35B-A3B on Splash: 45 to 48
   tok/s output, 1,270 to 1,350 tok/s on prompts, 19.7 s to first token on a
   22K prompt. The quality table below. And the prompt-size point: pi's system
   prompt is about 1.6K tokens against Claude Code's 19K to 33K, which decides
   whether a local model starts in seconds or minutes.
7. **Where the army idea died.** Three workers at once ran 6 to 15 minutes per
   task against 1 to 4 alone, because Splash plans one concurrent request at
   128K context. The skill now says run one at a time. Parallelism pays only
   while one worker compiles and another uses the GPU.
8. **Running it yourself.** Added 2026-12-23 on Elber's request. Four parts:
   the engine (`brew install incoai/tap/splash` plus the serve line), the
   worker (`npm i -g @earendil-works/pi-coding-agent` plus the
   `~/.pi/agent/models.json` provider block), the repo prerequisites
   (committed, `AGENTS.md`, `CONTRACT.md`, judge tests in an unmentioned
   folder), and the loop (one `pi` invocation per task, then check, diff,
   judge, commit). Sits after the parallel section so the argument lands
   before the mechanics, and immediately before the permission caveat.
9. **What this does not solve.** pi has no permission system, so workers ran
   with full user rights inside the repo. Only delegate in project folders.
   Link "Don't Give Your Agent Root". And the honest part: the plan, the
   contract and the judge tests were the thinking, and the cheap tier did none
   of it.
10. **Close.** The dividing line is not how big the task is. It is whether a
   contract and a judge exist. Where they do, the typing goes to the cheap
   tier. Where they do not, no model saves you.

## The one table

Six hard questions, thinking on, 12,000-token cap, from `REPORT.md`:

| Model, engine | Score | Total time |
| --- | --- | --- |
| Qwen4-35B-A3B, Splash | 6/6 | 2.6 min |
| Qwen3.6-35B-A3B, mlx-lm | 4/6 | ~24 min |
| Gemma 4 26B-A4B, mlx-lm | 5/6 | ~32 min |

One table, as in the last post. Everything else in prose.

## Title

Primary: **"Claude Planned It. Qwen Typed It."**

Alternates: "Twelve Tasks, Zero Lines", "The Worker Never Sees the Tests".

## Links

Internal, five:

- `/posts/2026-06-16-frontier-model-overqualified/` (the tier argument this
  post extends)
- `/posts/2026-12-20-full-speed-lasts-a-minute/` (the limits of this machine)
- `/posts/2026-09-27-agdog-launch/` (what agdog is)
- `/posts/2026-05-29-did-it-actually-work/` (the judge)
- `/posts/2026-06-04-dont-give-your-agent-root/` (the permission caveat)

External, three:

- https://github.com/dynaum/agdog (PUBLIC, verified)
- https://github.com/incoai/splash (Apache-2.0, verified via `brew info`)
- https://github.com/earendil-works/pi (MIT)

Not linkable: `CONTRACT.md`, `AGENTS.md`, `tasks/` and `tasks/judge/` are in
`.git/info/exclude`, so the public repo shows the result and the CHANGELOG but
never the scaffolding. The post quotes them instead.

## Cover plan

`python3 tools/gen-cover.py 2026-12-23-claude-planned-qwen-typed "a single drafting lamp lighting a signed technical drawing pinned above a long dark workbench, where small identical machines assemble parts from it in the shadow"`

Series palette appended by the tool. Check the render before committing.

## Facts verified against sources

- `logs/usage_log.csv`: 12 rows, every result `pass`, minutes summing to 81.3.
  Parallel column shows 3 workers on tasks 01-06, 2 on 08-09, 1 on 07/10/11/12.
- `REPORT.md` "Splash engine and Qwen4 (2026-12-22)": the tok/s, first-token
  and quality numbers above. mlx-lm 0.32 cannot load `qwen4_moe`.
- `NOTES.md`: the three findings from judging and the live check, and the
  parallel-worker result.
- `CHANGELOG.md` 0.6.0, dated 2026-12-23.
- `gh repo view dynaum/agdog`: PUBLIC.
- `brew info incoai/tap/splash`: 1.9.1, Apache-2.0.

## Open questions

1. Resolved: primary title, "Claude Planned It. Qwen Typed It."

## Length

Essay target is 800 to 1000 words. The argument sections come to about 920.
The examples section Elber asked for brings the prose to about 1,200. Accepted
as a deliberate overrun: the post is now a field note plus a runnable recipe.
2. Resolved: re-ran `cargo test` on 2026-12-23. 94 passed, 0 failed, which
   matches `NOTES.md`.

## Decisions

- Structure: "the line moved", chosen 2026-12-23.
- Keep the permission caveat about pi.
- One table only, prose for the rest.
- Date 2026-12-23, matching the 0.6.0 release.
- Examples section added on request, 2026-12-23, at the cost of the word target.
- Three code blocks of setup plus one delegate command. No install
  troubleshooting.
