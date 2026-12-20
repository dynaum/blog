# Design spec: "Full Speed Lasts 1.2 Minutes"

## One-sentence pitch

A fanless MacBook Air with a base M5 and 32 GB runs a 35B reasoning model and a
1024x1024 image model well enough to work with, and the useful part of the
measurement is not the speed, it is the three hard edges that decide what you
are allowed to run.

## Goals

- Answer the question the author actually asked the machine: how far does local
  inference go on a fanless laptop in December 2026, with numbers measured on
  that laptop rather than quoted from a vendor page.
- Open with the failure, not the win. DeepSeek V4 Flash was the reason the test
  started. 284B parameters, 13B active, smallest build 57 GB, machine has 32.
- Cover the four things asked for: reasoning quality, token output speed,
  runtime comparison, image generation.
- Make the three limits the spine, in this order:
  1. Active parameters, not total. Dense 27B gives 3 to 12 tok/s against 49 for
     a 35B MoE with 3B active, because about 150 GB/s of bandwidth sets the
     ceiling.
  2. Thermals. Full speed for about 1.2 minutes, then roughly 60 percent, stable
     from minute three. Qwen 53 to 32 tok/s, Gemma 46 to 26.
  3. Memory. One job at a time above a point. Gemma plus FLUX.2 klein coexist at
     30.3 GB peak, Qwen 35B plus any image model does not, and Docker Desktop
     reserves 8 GB before anything starts.
- Show the images the laptop produced, inline, with model and time per image in
  the caption. This is the first post in the series to carry figures.
- Keep the runtime comparison as the one table, since four runtimes against four
  measurements is a real matrix and prose would mangle it.
- Be exact about the machine. Base M5 chip, 32 GB, no fan. The 32 GB is
  load-bearing: a 20.4 GB model plus 9.5 GB of macOS does not fit in 16.

## Non-goals

- Not a claim that local replaces the API. The post recommends local for what it
  measured and says where the API still wins.
- Not an install tutorial. No brew commands, no download links, no step list.
  Name the runtime and the model, give the numbers, stop.
- Not a methodology section. No description of the harness, the prompt set, or
  how runs were averaged. The numbers are stated, the raw data is not published.
- Not an Apple versus NVIDIA piece. No comparison to a desktop GPU, no price per
  token against hosted inference, no hardware recommendation.
- No ComfyUI versus mflux claim. It was never measured. The published figure
  quoted in the report stays out of the post.
- Not a model review. Qwen and Gemma are not scored against each other on
  intelligence. The 18-question set says both solve it, and the interesting part
  is that all three misses hit the thinking cap.
- Do not call the machine "a base MacBook Air" without the memory number.
- No employer, no day-job framing. This post is about a laptop.

## The angle

The test started with a question that had a boring answer. DeepSeek V4 Flash
does not fit, and no amount of quantization closes a 25 GB gap. What replaced it
is more useful: a measurement of where a fanless laptop stops.

Three edges, and none of them is the model's quality.

The first is active parameters. A 35B MoE with 3B active runs 4x to 5x faster
than a dense 27B on the same machine, because memory bandwidth, not compute,
sets output speed. The number you budget for is active size, and the number you
budget memory for is total size. Those are two different numbers and most model
pages lead with neither.

The second is time. The Air holds full speed for about 1.2 minutes, then settles
near 60 percent and stays there. Every tok/s figure anyone quotes for a fanless
machine is the first-minute figure. A chat reply gets it. A 40-minute reasoning
run does not.

The third is memory, and it is the one that changes how you work. Above a
certain size you stop running a stack and start running one thing. Gemma plus a
fast image model fit together. The better reasoning model plus anything does
not. Docker takes 8 GB before you type a command.

Underneath: local inference on this machine is real and it is scheduled. You pick
one job, you get a predictable fraction of the brochure speed, and the limits
never surprise you twice. Predictable is what makes it usable.

Tone: field report. Numbers first, no enthusiasm, no disappointment.

## Proposed structure (~950-1000 words, essay)

1. **Hook, the model that does not fit.** DeepSeek V4 Flash, 284B with 13B
   active, smallest build 57 GB, laptop has 32. The question changes.
2. **The machine, stated once.** MacBook Air, base M5, 10 cores, 32 GB, no fan,
   macOS 26.6. Idle is 9.5 GB. Docker Desktop reserves 8 GB.
3. **What actually runs.** Qwen3.6-35B-A3B 4-bit at 20.4 GB, 49 tok/s fresh, 16
   of 18 on a reasoning set in 41 minutes. Gemma 4 26B-A4B at 15.4 GB, 42 tok/s,
   17 of 18 in 58 minutes. All three misses hit the 12,000-token thinking cap
   rather than reasoning wrong.
4. **Limit one: active parameters.** Dense 27B at 3 to 12 tok/s, bandwidth as the
   ceiling, MoE 4x to 5x faster, the two numbers to budget.
5. **The runtime table.** Same model, four runtimes, prompt tok/s, output tok/s,
   first token on a 22K prompt. mlx-lm reads prompts 1.5x to 2.8x faster, output
   lands within a few tok/s everywhere. One paragraph plus the table.
6. **Limit two: 1.2 minutes.** The throttle, the numbers before and after, and
   which of the two figures applies to which kind of work.
7. **Images, with figures.** FLUX.2 klein 4B at 22 s under Apache 2.0.
   Z-Image-Turbo at 95 to 108 s with the best photoreal and the best text.
   FLUX.3 klein up to 183 s with a restricted license. Qwen-Image-2.1-Turbo at
   74 to 149 s, research only, 5 GB of swap, deleted. All four spelled the shop
   sign correctly. Grid figure here, then the two sign figures.
8. **Limit three: one job at a time.** The coexistence numbers and the choice
   they force.
9. **Close.** The three edges restated as a scheduling rule, and the one honest
   sentence about where the hosted API still wins.

## Figures

First post in the series with inline images. `.prose img` already carries a
border, radius, and centered margin, and `.prose table` is styled. No template
or CSS work.

| File | Source | Treatment |
|---|---|---|
| `2026-12-20-full-speed-lasts-a-minute-grid.jpg` | `~/dev/local-models/results/images/grid.jpg` | resize to 1600px wide, JPEG q82 |
| `2026-12-20-full-speed-lasts-a-minute-sign-flux2.jpg` | `results/images/flux2-klein4b-q8/sign.png` | 1024 square, JPEG q82 |
| `2026-12-20-full-speed-lasts-a-minute-sign-zimage.jpg` | `results/images/zimage-turbo-q8/sign.png` | 1024 square, JPEG q82 |

Captions are an italic line under each image naming the model, seconds per
image, and license where it matters. PT-BR twin uses the same files with
translated captions.

## Links (internal)

- The Frontier Model Is Overqualified
  (/posts/2026-06-16-frontier-model-overqualified/) in section 3 or the close.
  That post argued the cheap tier belongs to open-weight models. This one prices
  the cheap tier at zero on hardware already bought.
- agdog: Your Monitor Does Not Know What an Agent Is
  (/posts/2026-09-27-agdog-launch/) in the memory section, on watching which
  process owns the gigabytes.

## Cover plan

Concept: a closed thin laptop on a dark desk, warm amber light escaping the seam
of the lid, faint heat shimmer rising above it, teal rim light along the edges.
Visual thesis: the whole machine is the furnace, and the heat is the limit.

Series palette handled by tools/gen-cover.py. No text in the image.

## Open questions

1. Title. Candidates:
   - "Full Speed Lasts 1.2 Minutes" (leaning)
   - "The Laptop Is a Scheduler Now"
   - "What Fits in 32 Gigabytes"
2. Slug: `full-speed-lasts-a-minute` (leaning) vs `what-fits-in-32-gb`.
3. Three figures or one. If the post reads heavy, cut the two sign images and
   keep the grid, which contains both signs already. Decide at draft.

## Decisions

- Spine: the three limits, not the speeds. Confirmed.
- Cover: fal, as with every other post in the series. Confirmed over generating
  it locally on the machine under test.
- One table (the four runtimes), everything else prose. Confirmed.
- Inline figures from the local test run, with model and time in the caption.
  Confirmed.
- Machine named precisely, with the 32 GB stated. Standing correction.
- Length: essay, 950 to 1000 words.
- Date: 2026-12-20.
