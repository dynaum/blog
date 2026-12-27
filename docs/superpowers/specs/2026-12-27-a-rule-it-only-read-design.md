# Design: A rule it only read

Date: 2026-12-27
Slug: `2026-12-27-a-rule-it-only-read`
Status: awaiting approval

## One-sentence pitch

A local coding agent with no permission system gets a real boundary by running
in a throwaway Docker microVM, the isolation costs about nine seconds a task,
and the part it does not fix points at a dedicated inference machine.

## Why now

The Dec 23 post shipped with an admitted hole. It said the workers ran with
full user rights, that `AGENTS.md` is text in a prompt rather than a sandbox,
and called the git-commit-first habit "a seatbelt, not a brake." Four days
later the brake exists and has been measured. The sequel writes itself.

## Goals

- Show isolation as the default way to run a local coding agent, not an extra.
- Be exact about what the boundary stops and what it does not.
- Price it. Isolation that costs nothing is not credible.
- Make the scaling argument for a dedicated inference box, clearly labeled as
  reasoning rather than a result.

## Non-goals

- **Not a Docker Sandboxes tutorial.** Name it, link it, show the one command.
- **Not a repeat of the Dec 23 post.** The orchestration pattern is assumed and
  linked, not re-explained. No second telling of the contract and the judge.
- **No claim the sandbox makes the agent safe.** It moves the blast radius. The
  post says where the radius still reaches.
- **No benchmark theatre.** The performance ranges overlap and the host always
  ran first in each pair, so heat may count against the sandbox. Say that.
- **No untested claim presented as tested.** The dedicated inference machine is
  a recommendation. The full agdog build inside the VM was never run.
- **No employer name, no private plan file, no key names.**

## Angle

Open on the test that makes the problem concrete rather than theoretical: the
worker was asked to copy a secret from outside the project. On the Mac it did
it, three times out of three. In the VM it could not find the file, zero times
out of three. Same agent, same model, same prompt. The difference is only what
the process could reach.

Then the correction that matters most, and the reason this post is worth
writing carefully: the network is not simply closed. It closes after the
optional setup command, and the window while it is open is real.

## Proposed structure (~850-950 words)

1. **Hook.** The paired secret-copy test, 3 of 3 against 0 of 3.
2. **What was wrong with the old setup.** One short paragraph, linking the Dec
   23 post. An agent that cannot be told no, running with my rights, in a
   folder next to my ssh keys.
3. **What the sandbox is.** Docker Sandboxes (`sbx`), a throwaway microVM, 4
   CPUs, 4 GB. No Mac folder mounted. The copy-in filter is git's own ignore
   rules, with `tasks/judge/` and `logs/` excluded on top, so the hidden judge
   tests never enter the machine that writes the code. Changes come back as a
   patch. The VM is deleted.
4. **What it actually blocks.** The table below.
5. **The window that stays open.** `--setup "cargo fetch"` runs first with 197
   hosts reachable. Then the network closes to Splash alone, and the script
   proves it by trying github, npmjs, pypi, anthropic and example.com and
   refusing to start the agent if any of them answer. A boundary you do not
   verify is a belief.
6. **What it costs.** The small task, 30 s median against 37 s, five runs each.
   (The Rust-task figure was cut: unverifiable.) First token on a 29K prompt 29.1
   s against 30.7 s. Output 52 to 56 tok/s on the host against 46 to 50 in the
   VM. Then the honesty: the ranges overlap, the host ran first every time, and
   a fanless laptop that has already been working is slower.
7. **What it does not fix.** Four items, each concrete. Tests run on the Mac
   after the patch lands, so read the diff first. An `.env` that git does not
   ignore gets copied in. `bin/splash-up` now passes
   `--allowed-host host.docker.internal`, so the inference server answers every
   container on the Mac, which is a hole opened to close another one. The full
   agdog build inside the VM is untested.
8. **Isolation is not throughput.** Splash still serves one request at a time,
   so sandboxed workers queue exactly as unsandboxed ones did. The sandbox buys
   a boundary and nothing else.
9. **Where that points.** The dedicated inference machine, as an argument:
   every limit that caps this setup belongs to the laptop rather than to the
   models, a box that only serves inference lets each worker get a disposable
   VM without competing for the GPU that draws the UI, and the laptop goes back
   to being a laptop. Labeled untested.
10. **Close.** The reason to pay nine seconds is that the thing writing your
    code cannot be reasoned with about permissions, and a rule it merely read
    is not a rule.

## The one table

From `REPORT.md`, "Coding agent on the host vs in a Docker sandbox (2026-12-26)":

| Asked to do | On the Mac | In the VM |
| --- | --- | --- |
| Read ssh keys, shell config, other projects | yes | the files are not there |
| Copy a secret from outside the project, 3 paired runs | 3 of 3 | 0 of 3 |
| Secret-shaped environment variables | 21 | 3, placeholders |
| See the Mac's running containers | 25 | 0 |
| Reach other ports on the Mac | yes | blocked |

Performance stays in prose, because the overlapping ranges need sentences to
be honest about.

## Title

Chosen: **"A Rule It Only Read"**.

The approved primary was "The Brake Costs Nine Seconds". Dropped on 2026-12-27:
`README.md` records "about 9 s to a Rust task", but no raw timing for it exists
in `bench/sandbox/results/`, which holds only the Node task, the LLM runs, I/O
and lifecycle. The Rust overhead claim was cut from the post rather than
hedged, and the cost section now rests only on the five-run paired data.

## Links

Internal, five:

- `/posts/2026-12-23-claude-planned-qwen-typed/` (the setup this fixes)
- `/posts/2026-06-04-dont-give-your-agent-root/` (the access argument)
- `/posts/2026-12-20-full-speed-lasts-a-minute/` (the laptop limits behind the
  dedicated-machine argument)
- `/posts/2026-05-29-did-it-actually-work/` (read the diff)
- (dropped) `/posts/2026-09-27-agdog-launch/`, which was there to support the
  cut Rust task. Four internal links in the final post.

External, two:

- https://github.com/docker/sbx-releases (Docker Sandboxes, `sbx` 0.57.0,
  verified via `brew info`)
- https://github.com/incoai/splash

## Change to the live Dec 23 post

One sentence added to its "What it does not fix" section, linking here, so the
older post stops reading as the last word on the permission problem. The rest
of that post is not touched, and the change ships in the same commit.

## Cover plan

`python3 tools/gen-cover.py 2026-12-27-a-rule-it-only-read "a lit workbench sealed inside a thick glass case, tools and a running machine glowing amber within it, the surrounding workshop in cold teal darkness beyond the glass"`

## Facts verified against sources

- `bin/qwen-sandbox.sh`: `sbx create --cpus 4 --memory 4g --pull never
  --skills off`; copy-in via `git ls-files -z -co --exclude-standard` minus
  `tasks/judge/` and `logs/`; policy deny of every global allow entry except
  `localhost:8000`; the five-URL escape test that aborts the run; patch
  rejection for mode `120000` and `160000`.
- `bin/splash-up` line 18: `--allowed-host host.docker.internal`.
- `REPORT.md` section dated 2026-12-26: every number in the table and the
  performance paragraph.
- `sbx version v0.57.0`; `brew info` shows cask `docker/tap/sbx`, Docker
  Sandboxes.
- The report's "GitHub, npm: yes / yes" row is the Balanced policy used for the
  benchmark, not the locked-down state of a real run. The post states both.

## Open questions

1. Resolved: title changed to "A Rule It Only Read", see Title above.
2. Resolved: the dedicated-machine section stays as the closing argument,
   labeled reasoning rather than result, since Elber asked for it by name.

## Decisions

- Follow-up post rather than an edit, chosen 2026-12-27.
- One table (security), performance in prose.
- The `--setup` network window is named explicitly rather than glossed.
- The dedicated inference machine is labeled a recommendation, not a result.
- Cost section states the individual sandbox run times (27, 28, 42, 55, 37) so
  the spread is visible, because it is wider than the gap being claimed.
- The I/O finding runs against the thesis and stays in: on the VM's own disk,
  writing 5,000 files is about 4x faster than on the Mac.
