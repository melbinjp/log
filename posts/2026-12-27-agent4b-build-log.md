---
title: Why my 4 GB coding harness broke a working 3B model (and what I changed)
description: Why stateless prompts and a 320-token cap broke coding on 4 GB VRAM, and what changed in agent4b.
date: 2026-12-27
updated: 2026-12-27
slug: agent4b-build-log
---

I am building `agent4b` around one simple constraint: run a small open-weight coding model locally on a 4 GB consumer GPU with zero external API calls at runtime.
The current controller model is `Nanbeige4.3-3B` (Apache-2.0, 4.17B total, 3B active), running in 4-bit `Q4_K_M` quantization.
The model stays bounded to planning and tool calls while plain code owns state, edits, and test verification so the model can never mark its own work as passed.

This is a living log. I will add new sections below only when a real stage clears or fails public benchmarks.

## Why I truncated thinking and dropped conversation state in the first place

On paper, my first harness design (`v0.2.0`) made total sense for a 4 GB card.

One 4-bit copy of `Nanbeige4.3-3B` plus a single 8K `q8_0` KV cache already uses about 3.25 GiB of VRAM.
There is no room in 4 GB for multiple model copies or four concurrent conversation caches.
Because I wanted parallel coding tasks to share one local GPU without out-of-memory crashes or cache cross-talk, I built a stateless prompt loop.
On every step, the harness packed the current task state and file slices into a fresh 4K to 6K prompt, asked for one tool call, and freed the GPU right away for the next worker.

I also added a hard 320-token reasoning budget on every turn.
Left uncapped, `Nanbeige4.3-3B` writes long reasoning chains because it is trained for hard math and coding.
On a 5.8 tok/s integrated Vulkan GPU, uncapped thinking made every small edit crawl and risked blowing past the tight per-turn frame budget.
Capping thinking at 320 tokens kept every turn short and predictable.

## How my own smoke tests hid the damage

Both choices looked right at first. The early numbers agreed.
My own internal workspace tasks passed (7/7 on basic file and state checks, 5/8 on harder multi-step tasks).
Single-turn tool calling on `BFCL v3` even went up, moving from 81/100 on the raw base model to 87/100 in the harness and 89/100 after a small LoRA fine-tune.
That fine-tune cut mean thinking length from 927 characters down to 306 characters and hit 5/5 turn-1 edits on my internal checks, so it felt faster and sharper.

Then I ran standard public coding suites on the exact same quantized weights (`EvalPlus HumanEval+` 40-task slice, `EvalPlus MBPP+` 40-task slice, and 12 pure-Python `SWE-bench Verified` issues).

| Public benchmark | Raw base (1-shot, no harness) | `v0.2.0` base (stateless + 320 cap) | `v0.2.0` LoRA tuned |
|---|---|---|---|
| `EvalPlus HumanEval+` (40 tasks) | 37/40 (92.5%) | 2/40 (5.0%) | 26/40 (65.0%) |
| `EvalPlus MBPP+` (40 tasks) | 28/40 (70.0%) | 3/40 (7.5%) | 10/40 (25.0%) |
| `BFCL v3` (100 single-turn tasks) | 81/100 (81.0%) | 87/100 (87.0%) | 89/100 (89.0%) |
| `SWE-bench Verified` (12 issues) | Not run | 0/12 (0 patches) | 0/12 (0 patches) |

The raw 1-shot base run also used the 320-token cap and still hit 92.5% on `HumanEval+`, because a single-turn code reply prints right after thinking ends.
Inside the multi-step harness, the exact same weights collapsed from 92.5% down to 5.0%.

Two design bets compounded against each other:

1. **Step-by-step amnesia.** Rebuilding a fresh stateless prompt on every turn threw away both the model's earlier reasoning and the KV cache. On `HumanEval+`, the base harness hit 47 repeated attempts and burned 489,821 tokens to pass 2 tasks, compared to 31,309 tokens for 1-shot base.
2. **Mid-thought cutoffs and early bailouts.** Forcing multi-step debugging and tool call formatting inside 320 reasoning tokens cut the model off right before emitting a valid edit. And fine-tuning on short synthetic traces did not fix reasoning; it taught the model to stop early with empty final answers (6/40 on `HumanEval+`, 15/40 on `MBPP+`, and 6/12 on `SWE-bench`, versus 0 for the base model).

Single-turn `BFCL v3` kept climbing because one-turn tool selection does not need multi-turn memory.
My own smoke tests looked healthy because they were small enough to finish before amnesia mattered.

## What I changed in `v0.3.0` (before touching weights again)

I stopped fine-tuning. Then I threw out the stateless per-turn reset and the 320-token reasoning cap.

Instead, `v0.3.0` keeps a standard multi-turn conversation loop alive across steps and compacts old tool output in a way that preserves the shared KV prefix.
I tested whether that still fits on a real 4 GB GPU (`GTX 1650`, `q8_0` KV cache).
At 8K context (1 slot), `Nanbeige4.3-3B-Q4_K_M` used 3,143 of 4,096 MiB VRAM (953 MiB headroom) at 30.7 tok/s.
At 12,288 context across 2 slots, it used 3,548 of 4,096 MiB at 34.9 to 40.7 tok/s aggregate.
The VRAM fear that drove the stateless design turned out to be avoidable without wiping the cache every turn.

Re-running the exact same public slices on the unmodified base model gave a completely different picture:

| Public benchmark | `v0.2.0` base | `v0.3.0` unmodified base | Notes |
|---|---|---|---|
| `EvalPlus HumanEval+` (40 tasks) | 2/40 (5.0%) | 37/40 (92.5%) | 85.6% KV prefix hit rate; matches raw 1-shot base |
| `EvalPlus MBPP+` (40 tasks) | 3/40 (7.5%) | 26/40 (65.0%) | 86.5% KV prefix hit rate |
| `BFCL v3` (100 tasks) | 87/100 (87.0%) | 85/100 (85.0%) | Unmodified base, temp 0.0 |
| `SWE-bench Verified` (12 issues, offline) | 0/12 (0 patches) | First real solve (`pallets__flask-5014`, 11 steps) | 5/12 patches generated; network disabled |

Fixing the harness recovered 87.5 percentage points on `HumanEval+` and produced the first real offline `SWE-bench` solve without changing a single model weight.

## Active work now (27 December 2026)

Now that the unmodified base loop matches raw coding accuracy without amnesia, I am running the next training stage on full-CoT multi-turn trajectories (zero overlap with the 204 held-out eval IDs) followed by verifiable-reward RL (`RFT` + `RLVR`).
Unlike the earlier short synthetic dataset, every training trace keeps full reasoning and multi-turn recovery so the model does not learn early empty exits.

The promotion rule is strict: no tuned checkpoint replaces base unless it holds parity across the public coding suites (`HumanEval+`, `MBPP+`, `BFCL v3`, and offline `SWE-bench`) and runs cleanly inside the 4 GB VRAM budget.
I will append the measured post-training numbers here once this run finishes, whether it beats base or regresses.
