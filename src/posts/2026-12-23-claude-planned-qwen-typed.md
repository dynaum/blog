---
title: "Claude Planned It. Qwen Typed It."
subtitle: "A release shipped overnight on a fanless laptop. A 35B open-weight model wrote every line of source and test code. The frontier model planned, judged, and never touched src/."
date: 2026-12-23
description: "How a release got built with a frontier model as orchestrator and judge and a local open-weight model as the worker. The contract that makes delegation safe, the hidden tests the worker never sees, the real numbers from 12 tasks, and why three parallel workers were slower than one."
cover: /assets/img/2026-12-23-claude-planned-qwen-typed.png
coverAlt: "A hanging shop lamp throws a warm amber light on a large technical drawing pinned to a dark teal wall. Below it, a long workbench crowded with old machines and tools sits almost entirely in shadow."
---

Seven of my Claude Code sessions were parked and doing nothing. The monitor showed all seven working. Ninety-four passing tests had no opinion about it.

The code was correct. The assumption under it was wrong. Claude Code rewrites a few metadata lines in an idle session's transcript every 30 to 60 seconds, so the file's modified time stays fresh while the newest real entry is days old. Freshness by file time means every parked session looks busy forever.

No test in that suite could have caught it. The fixtures were built from the same wrong idea. Finding it took running the monitor on a real machine and knowing which number to distrust.

Every line of the code that bug lived in was written by a 35B open-weight model, on a laptop with no fan.

## What shipped

[agdog](/posts/2026-09-27-agdog-launch/) [0.6.0](https://github.com/dynaum/agdog) went out this morning. Twelve task files, eleven features and one CI fix. All twelve passed on the first attempt. About 81 minutes of worker time, an hour and forty-five of wall clock, most of it overnight. Ninety-four tests, zero clippy warnings, eighteen hidden tests the workers never saw.

The frontier model wrote no source code at all. It ran `cargo fmt` on two diffs. That was the entire extent of its typing.

## Two jobs, not one

I wrote in June that [the frontier model is overqualified](/posts/2026-06-16-frontier-model-overqualified/) for most of what people send it. The examples then were clerical: summarizing, tagging, routing. The line has moved. The cheap tier now writes code that ships in a release.

The other half has not moved. Deciding what to build, choosing which assumption to distrust, and judging whether the result is actually right still belongs to the expensive model, and that half decides whether the whole thing works.

## The contract is what makes it safe

Handing production code to a local model sounds reckless until you see how little it gets to decide.

Before any worker started, we fixed the interfaces. `CONTRACT.md` holds the names, signatures, types, and which role owns which file. `AGENTS.md` holds the rules: stay in this repo, edit only the files your task names, never touch the contract or the judge, never delete anything, never run git commit, run your check and stop.

Then one task file per unit of work:

```
## Files to edit
- src/model.rs: add `pub enum Activity` and the `local_model` field on `Agent`.
- src/classify.rs: add `classify_with`; make `classify` call it with Activity::Unknown.

## Notes
- SplashStats derives Debug, Clone, PartialEq, Default but not Serialize.
  That is why the field is #[serde(skip)].

## Check (run at the end)
`cargo fmt && cargo test`
Every line must say ok.
```

That is the whole job. No design choices, no exploring the codebase, no deciding what good looks like. The worker types what the contract already settled, runs one command, and stops. The quirks it would have burned an hour discovering are handed to it in the Notes section, because the expensive model already paid for that hour.

## A worker saying "done" counts for nothing

Eighteen judge tests lived outside the workers' worktrees. The workers never saw them, so they could not write code that satisfies a test instead of the requirement.

After each task: run the check, read the diff, run the judge, commit on green. A failure becomes a new task file quoting the exact failing output. Three failures on one task and the run stops and comes back to me.

The final gate was clippy, fmt, the full suite, the hidden tests, and a live run on this machine. The live run found the seven idle sessions. Reading one diff found a panic nobody had asked about: the timestamp parser sliced strings by byte index, so a single non-ASCII character would crash the monitor. [Checking the output is the job](/posts/2026-05-29-did-it-actually-work/), and a green suite is not the check.

## Fast enough to be worth doing

Qwen4-35B-A3B on Splash wrote at 45 to 48 tokens a second and read prompts at about 1,300. First token on a 22,000-token prompt took 19.7 seconds.

Tokens per second turned out to be the boring number. This is the one that changed my mind:

| Model, engine | Six hard questions | Total time |
| --- | --- | --- |
| Qwen4-35B-A3B, Splash | 6/6 | 2.6 min |
| Qwen3.6-35B-A3B, mlx-lm | 4/6 | 24 min |
| Gemma 4 26B-A4B, mlx-lm | 5/6 | 32 min |

Qwen4 answered all six in under three minutes. The two models I had been running took ten times longer to do worse. The gap is not throughput, it is how many thinking tokens each one spends before it commits to an answer.

One more number decides whether this is usable at all. The worker agent I used, pi, has a system prompt of about 1.6K tokens. Claude Code's runs 19K to 33K. On a local model, prompt size is wall-clock time before the first word appears.

## The army did not work

I started with three workers at once, each in its own git worktree. Tasks that take one to four minutes alone took six to fifteen. Splash plans a single concurrent request at 128K context, so three workers mostly queue behind each other on one GPU. The skill I wrote now says run one at a time. Parallelism pays only in the window where one worker is compiling and another is generating.

## Running it yourself

Four parts: an engine, a worker, a repo that states its rules, and a loop.

The engine is [Splash](https://github.com/incoai/splash), Apache-2.0, built for Apple silicon. It streams the experts of a mixture-of-experts model from the SSD, which is why a 32.8 GB model runs on a 32 GB machine at all.

```bash
brew install incoai/tap/splash
splash serve --model unsloth/Qwen4-35B-A3B-GGUF:UD-Q4_K_M \
  --port 8000 --language-only --max-cache-disk 0 --max-context 128K
```

First load takes about 30 seconds and it frees the memory again after 10 idle minutes. You now have an OpenAI-compatible API on `127.0.0.1:8000/v1`.

The worker is [pi](https://github.com/earendil-works/pi), MIT, a coding agent small enough to be worth pointing at a local model.

```bash
npm i -g @earendil-works/pi-coding-agent
```

Add the provider to `~/.pi/agent/models.json`:

```json
{ "providers": { "splash": {
  "baseUrl": "http://127.0.0.1:8000/v1",
  "api": "openai-completions",
  "apiKey": "local",
  "models": ["unsloth/Qwen4-35B-A3B-GGUF:UD-Q4_K_M"]
} } }
```

The repo needs three things before the first task: everything committed, an `AGENTS.md` with the rules above, and a `CONTRACT.md` your orchestrator writes and the workers may read but never edit. Keep your judge tests in a folder the task files never mention.

Then one command per task:

```bash
pi --provider splash --model unsloth/Qwen4-35B-A3B-GGUF:UD-Q4_K_M \
   --thinking high --no-session --mode json \
   "You are the classify worker. Read tasks/07-activity.md and do exactly that
    task. Follow the rules in AGENTS.md and CONTRACT.md. Run the task's check
    command at the end, then stop and report in 3 lines or fewer." \
   > logs/workers/classify.jsonl
```

`--mode json` writes every event, thinking included, so a failed task can be diagnosed from the end of that log instead of guessed at. Then you run the check yourself, read `git diff`, run the hidden judge, and commit on green.

Wrap that in a script once and each task becomes one command. Write the orchestrator rules down too, because the discipline that decides the outcome is not writing the code yourself when a worker is slow and you can already see the fix.

## What it does not fix

pi has no permission system. The workers ran with my full rights. Every rule in `AGENTS.md` is text in a prompt, not a sandbox, and [a prompt is not a permission](/posts/2026-06-04-dont-give-your-agent-root/). So I delegate only inside a project folder, in git, with everything committed before the first task, which makes a bad run one `git checkout .` away. That is a seatbelt, not a brake. Since publishing this I moved the workers into a throwaway VM, and [measured what that does and does not stop](/posts/2026-12-27-a-rule-it-only-read/).

The honest part is the split itself. The plan, the contract, and the judge tests were the thinking, and the cheap tier did none of it. [The laptop has hard limits](/posts/2026-12-20-full-speed-lasts-a-minute/) and the model running on it has harder ones.

The question was never how big the task is. Twelve tasks went to a model I would not trust with a vague instruction, and all twelve landed on the first try, because not one of them was vague. Write the contract, hold the tests back, read every diff, and the typing becomes cheap tier work.

Skip any of those three, and no model is big enough to save you.
