---
title: "Full Speed Lasts 1.2 Minutes"
subtitle: "I spent a day measuring what open source models do on a fanless MacBook Air. The speeds were better than I expected. The three limits underneath them are the part worth knowing before you plan work around this machine."
date: 2026-12-20
description: "Local inference measured on a MacBook Air with a base M5 and 32 GB: a 35B reasoning model at 49 tokens per second, four runtimes compared, and 1024x1024 images in 22 seconds. Three hard limits decide what you are allowed to run: active parameters, 72 seconds of full speed, and memory."
cover: /assets/img/2026-12-20-full-speed-lasts-a-minute.png
coverAlt: "A thin closed silver laptop on a dark desk, a bright bar of amber light escaping the seam of its lid and reflecting on the surface below, the room around it in near-black."
---

I went looking for DeepSeek V4 Flash on my laptop. 284 billion parameters, 13 billion active, and the smallest build anyone publishes is 57 GB. The laptop has 32.

No amount of quantization closes a 25 GB gap. So the question changed. Not whether the big one runs, but how far a fanless machine goes before it stops.

I spent a day finding out.

## The machine

MacBook Air. Base M5, ten cores, 32 GB of unified memory, no fan, macOS 26.6.

The memory number matters more than the chip. macOS and my usual apps idle at 9.5 GB, and Docker Desktop reserves 8 GB the moment it launches, before a single container runs. Quit Docker or lose a third of the machine.

## What runs

Qwen3.6-35B-A3B at 4-bit, 20.4 GB, writes at 49 tokens per second. On an 18-question reasoning set it got 16 right in 41 minutes. Gemma 4 26B-A4B, 15.4 GB, writes at 42 tok/s and got 17 right in 58 minutes.

All three misses across both models were the same failure. Each one hit a 12,000-token thinking cap partway through, not a wrong answer. Both models solve the set. Qwen reaches the end with fewer thinking tokens, so answers arrive sooner.

A working reasoning model on a laptop with no fan. Now the limits.

## Limit one: active parameters, not total

I tried the dense Qwen3.6-27B. It wrote at 3 to 12 tokens per second.

Same machine, smaller model on paper, ten times slower than the 35B. Output speed here is set by memory bandwidth, around 150 GB/s, and a dense model reads every parameter for every token. A mixture-of-experts model with 3 to 4 billion active reads a slice of itself, so it runs 4x to 5x faster while being bigger.

Two numbers, two budgets. Total size tells you whether the model fits in memory. Active size tells you how fast it writes. Most model pages lead with neither.

## The runtime decided more than I expected

Same model, four runtimes, same prompts.

| Runtime | Prompt tok/s | Output tok/s | First token, 22K prompt |
| --- | --- | --- | --- |
| mlx-lm 0.32 (MLX 4-bit) | 941 | 42 | 32 s |
| llama.cpp 1.2 (GGUF) | 646 | 30 | 49 s |
| Ollama 0.40 (GGUF) | 590 | 35 | 47 s |
| Ollama 0.40 (MLX engine) | 356 | 40 | 82 s |

Output speed lands within a few tokens per second across all four, which is the bandwidth ceiling showing up a second time. Prompt reading does not. mlx-lm reads 1.5x to 2.8x faster, and on a 22,000-token prompt the difference is 32 seconds against 82 before the first word appears. Point a coding agent at a local model and that gap is most of the experience.

mlx-lm does not win everything. On Qwen with short prompts, Ollama wrote 12 percent faster, 55 tok/s against 49. Its build of the model is 23 GB instead of 20.4, which pushed this Mac into swap, and swap costs more than the 12 percent is worth.

## Limit two: 1.2 minutes

The Air holds full speed for about 72 seconds. Then it settles near 60 percent and stays there.

Qwen drops from 53 to 32 tok/s. Gemma from 46 to 26. Both stay flat from minute three through minute ten, so this is one step down into a second gear, not a slow fade.

Every speed quoted for a fanless machine is the first-minute speed. A chat reply gets it. A 40-minute reasoning run gets the other number, and the other number is the one to plan with.

## Images

mflux, 1024x1024, five prompts through four models.

![A grid of twenty generated images, four models down and five prompts across: a portrait, a mug, a shop sign, a forest landscape, and a flat illustration of a fox reading a book.](/assets/img/2026-12-20-full-speed-lasts-a-minute-grid.jpg)

*Top to bottom: Z-Image-Turbo, FLUX.2 klein 4B, FLUX.3 klein, Qwen-Image-2.1-Turbo. All generated on the Air.*

FLUX.2 klein 4B returns an image in 22 seconds under Apache 2.0. Z-Image-Turbo takes 95 to 108 seconds and gives the best photorealism. FLUX.3 klein takes up to 183 seconds and ships under a restricted license. Qwen-Image-2.1-Turbo runs 74 to 149 seconds, allows research use only, pushed 5 GB into swap, and got deleted.

All four spelled the text on a shop sign correctly, which local models could not do reliably two years ago. Look at the window decals behind the first one and the old failure is still sitting there.

![A long weathered wooden sign mounted above an open bakery doorway, FRESH BREAD DAILY carved in dark letters, loaves visible through the window to the left.](/assets/img/2026-12-20-full-speed-lasts-a-minute-sign-flux2.jpg)

*FLUX.2 klein 4B, 22 seconds.*

![A wooden sign hanging from two chains against a white clapboard storefront, FRESH BREAD DAILY in thick white letters with dark shadows.](/assets/img/2026-12-20-full-speed-lasts-a-minute-sign-zimage.jpg)

*Z-Image-Turbo, 95 seconds.*

Four times the wait buys a cleaner sign and a better photograph. For a thumbnail, a draft, or anything that gets looked at once, 22 seconds and Apache 2.0 wins.

## Limit three: one job at a time

Gemma and FLUX.2 klein run together. Peak 30.3 GB, no new swap, the image taking 35 seconds instead of 22 and the model slowing to 12 tok/s while the render runs.

Qwen 35B plus any image model does not fit. Not slower. Does not fit.

Disk is the quieter version of the same problem. The two reasoning models and three image models I kept take about 65 GB and leave 24 GB free, so trying a new model now means deleting an old one first.

Above a certain size the laptop stops being a stack and becomes a queue. You run the reasoning model, or you run the image model, and [knowing which process owns the gigabytes](/posts/2026-09-27-agdog-launch/) turns from a curiosity into how you plan an afternoon.

## What it adds up to

Three edges. Active parameters set the speed. Seventy-two seconds sets the honest number. Memory decides how many things you are allowed to run at once.

None of them surprises you twice, and that predictability is what makes the machine usable for real work rather than for demos.

The hosted frontier model still wins when I need the hard ten percent, a long context, or an answer inside two seconds. The rest, the summarizing and tagging and routing I argued belongs on [smaller and cheaper models](/posts/2026-06-16-frontier-model-overqualified/), now runs on hardware I already paid for, at a speed I can predict and a cost of nothing.
