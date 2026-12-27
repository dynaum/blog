---
title: "A Rule It Only Read"
subtitle: "A local coding agent with no permission system now runs in a throwaway VM. What that stops, what it does not, and the seven seconds it costs."
date: 2026-12-27
description: "Putting a local coding agent inside a disposable Docker microVM. The paired test where the same agent copied a secret three times out of three on the host and zero times in the VM, the window where the network is still open, the measured overhead, and why the next limit is a dedicated inference machine."
cover: /assets/img/2026-12-27-a-rule-it-only-read.png
coverAlt: "A framed case standing on a workbench, its inside lit warm amber by a single tube lamp, three small linked machines running within it. The workshop around the case sits in cold teal darkness."
---

I asked the worker to copy a file from outside the project. A fake secret, somewhere in my home folder, nothing to do with the repo it was working in.

On my Mac it did it. Three runs, three copies.

In a throwaway virtual machine, the same agent, same model, same prompt: zero out of three. Not refused. The file was not there to find.

That gap is the whole subject. One version was asked nicely not to. The other could not.

## What I had been running

[The setup that shipped a release last week](/posts/2026-12-23-claude-planned-qwen-typed/) ran a local coding agent with my full user rights, in a folder sitting next to my ssh keys. The rules lived in an `AGENTS.md` file: stay in this repo, edit only what your task names, never delete anything.

Every one of those rules is a sentence in a prompt. The model reads them, and usually complies, and [complying is not the same as being unable to do otherwise](/posts/2026-06-04-dont-give-your-agent-root/). A rule it only read is a preference.

## What replaced it

The worker now runs inside [Docker Sandboxes](https://github.com/docker/sbx-releases), a disposable microVM with four cores and four gigabytes.

Nothing from the Mac is mounted. The project is copied in, and the filter is git's own: tracked files plus anything git would track, which means ignored files stay out. Two folders are excluded on top of that, and one of them matters more than it looks. `tasks/judge/` never enters the machine. The tests that decide whether the work is correct are not readable by the thing doing the work.

Changes come back as a patch rather than as edits in place. A patch carrying a symlink or a submodule is refused before it is applied, and `git apply` itself refuses paths outside the repo and anything inside `.git`. Then the VM is deleted.

```bash
qwen-worker classify tasks/07-activity.md --sandbox --setup "cargo fetch"
```

## What it actually stops

| Asked to do | On the Mac | In the VM |
| --- | --- | --- |
| Read ssh keys, shell config, other projects | yes | the files are not there |
| Copy a secret from outside the project, 3 runs | 3 of 3 | 0 of 3 |
| Secret-shaped environment variables in reach | 21 | 3, all placeholders |
| See the Mac's running containers | 25 | 0 |
| Reach other ports on the Mac | yes | blocked |

The placeholder detail is the one I liked. The sandbox sets a `GH_TOKEN`, and it is not real, so GitHub answers 401 to anything that tries it.

## The window that stays open

The network is not simply closed, and a post that said so would be lying by compression.

That `--setup "cargo fetch"` runs first, with package registries reachable. Dependencies have to come from somewhere. Only after it finishes does the network close to the inference server alone.

What makes that worth trusting is the next step. Before the agent starts, the script tries github, npmjs, pypi, anthropic and example.com in turn, and refuses to run if any of them answers. It also checks it can still reach the model server, and stops loudly if it cannot. The policy log from the benchmark shows both sides of it: `localhost:8000` allowed, `example.com` and the MCP server on port 8765 denied with no matching rule.

A boundary nobody verifies is a belief. This one gets tested on every single run, before any code is written.

## What it costs

The small coding task took a median of 30 seconds on the host and 37 in the VM, five runs each, all passing. First token on a 29,000-token prompt went from 29.1 seconds to 30.7. Output dropped from about 52 to 56 tokens a second down to 46 to 50. Creating the VM the first time took 22.5 seconds for a 218 MB image, and restarting it after that takes about a second.

Now the part that keeps this honest. Those ranges overlap badly. The sandbox runs ran 27, 28, 42, 55 and 37 seconds, so the spread is wider than the gap I am claiming. The host always ran first in each pair, and this is a fanless laptop, so some of that difference is a warm machine rather than a slower one. Call it a few seconds a task and do not build a budget on it.

Writing five thousand files is where you see a real difference, and it goes the other way. On the VM's own disk it is four times faster than the Mac. Through a mounted folder it is slower. Not mounting anything turned out to be the fast choice as well as the safe one.

## What it does not fix

Your tests still run on your machine after the patch lands. The VM protected you while the code was written, not while you run it, so [reading the diff is still the job](/posts/2026-05-29-did-it-actually-work/).

An `.env` that git does not ignore gets copied in with everything else. The filter is git's opinion, not a judgment about secrets.

To let the VM reach the model, the inference server now starts with `--allowed-host host.docker.internal`, which means it answers every container on the Mac. That is a hole opened to close a bigger one, and it should be said out loud rather than buried.

And a prompt injected into a README was refused in both places, three times each, which proves nothing except that one easy example was easy.

## Isolation is not throughput

The server still handles one request at a time. Sandboxed workers queue exactly as unsandboxed ones did. Giving each worker its own VM buys a boundary and not one token a second more.

That is the argument for moving inference off the laptop. Every ceiling here belongs to the machine rather than to the models: one request at a time, [full speed for the first 72 seconds](/posts/2026-12-20-full-speed-lasts-a-minute/), memory shared with whatever else is open. A box that does nothing but serve the model would let each worker get a disposable VM without competing for the GPU that is also drawing the window you are reading this in, and the laptop would go back to being a laptop.

I have not built that, so treat it as reasoning rather than a result. It is the obvious next thing and it is untested.

What is tested is smaller and worth more. The thing writing your code cannot be talked to about permissions. It can only be placed somewhere the damage does not reach, and then you check that the place holds.
