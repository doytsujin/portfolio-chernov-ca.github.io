# The Same Decisions in Assembly, WebAssembly and WebGL

*By [Alexander Chernov](https://www.linkedin.com/in/thedoytsujin/). First published on LinkedIn, 2026-12-17. [Read the original](https://www.linkedin.com/pulse/same-decisions-assembly-webassembly-webgl-alexander-chernov-bnsec/).*

---

System One, the small trained model that judges requests to Agentic Datasets under Brain API, now runs in three runtimes written without any machine-learning framework: x86-64 assembly, Rust compiled to WebAssembly, and WebGL2 shaders in a browser. On 18,067 held-out judgments over 3,393 requests, with 32-bit weights, all three produced the same tokens and the same decision as an independent reference on every request, and no score differed from the reference's by more than 0.000052. Every runtime repeated its own output byte for byte. With the assembly runtime as the judge, Agentium DB's evaluation held all three of its checks, with 3,393 of 3,393 decision records byte-identical to Brain API's own.

A judge that computes from a 39,992-byte binary or a 103,345-byte WebAssembly module and a weights file can be run, and its recorded judgments recomputed, without a GPU framework stack. The cost is time: the assembly runtime takes 17 to 24 times as long as the GPU judge.

## Why a judge needs its own runtime

System One answers one typed question for each capability that policy admitted: is the request within the scope of this capability? Policy decides what may run; the model's judgement informs which admitted capability is selected, and every decision record carries the model's version. That makes the model's computation part of the evidence for each decision.

The trained model runs on a GPU under PyTorch, a stack of several gigabytes. A runtime small enough to read, that computes the same scores from the same weights file, makes each recorded judgement recomputable on an ordinary CPU or in a browser. That is the property measured here.

## Three runtimes and a reference

System One is Qwen2.5-0.5B-Instruct and Qwen2.5-1.5B-Instruct with trained LoRA adapters, as published on model.brainapi.org. Each trained model was exported to the runtimes' own weights file in two encodings: 32-bit floats (f32), and 8-bit integers in blocks of 32 with a 16-bit scale per block (q8). The f32 files are 1.98 GB for the 0.5B and 6.18 GB for the 1.5B; the q8 files are 529 MB and 1.64 GB.

- **R1, x86-64 assembly.** Written in NASM: a static Linux binary of 39,992 bytes with no C library, using AVX2, FMA and F16C instructions, reading prompts on standard input and writing scores on standard output. It ran at 16 threads on a laptop CPU, a Ryzen 7 7735HS.
- **R2, WebAssembly.** Rust with no dependencies, compiled to `wasm32` with 128-bit SIMD: a module of 103,345 bytes, run in Node and in Chrome.
- **R3, WebGL2.** R2's module with each layer's weight products moved to fragment shaders: a module of 100,777 bytes and 11,432 bytes of shader code, run in Chrome on the laptop's RTX 4060 GPU.
- **The reference.** A NumPy implementation in 32-bit floats, checked first against the PyTorch model on the CPU: the same tokens on all 18,067 held-out prompts and, on 1,000 of them sampled in advance, scores within 0.0000104 for the 0.5B and 0.0000028 for the 1.5B.

Each runtime carries its own tokenizer and computes the whole forward pass itself. R2 and R3 run the 0.5B in both encodings and the 1.5B in q8 only, because the 1.5B's f32 file does not fit in WebAssembly's 4 GiB memory.

The idea of writing model inference directly in NASM comes from llm.asm. No code from it was used.

![Figure. Ten runtime files against the reference and the GPU judge, on 18,067 held-out judgments over 3,393 requests: decisions equal to the reference's, held-out accuracy beside the GPU judge's, the same bytes on repeats, and the median time per request on a log scale beside the GPU judge's.](system-one-native-runtimes/fig_results.webp)

## The bars, fixed before anything was measured

Five claims and their bars were fixed before any runtime was written.

- **The same score.** Every token the reference's; in f32, every score within 0.0001 of the reference's (0.001 on the GPU) and the same decision on every request (99.9% on the GPU); in q8, the same tokens and decisions.
- **As accurate as the GPU judge.** Held-out accuracy within 0.1 point of the PyTorch judge in f32 and 0.5 point in q8, either way.
- **It repeats.** The same output bytes for the same prompt across thread counts, across runs, and between Node and Chrome.
- **Off the GPU.** R1 in q8 no slower than the GPU judge at the median.
- **Unchanged inside Brain API.** Agentium DB's evaluation, run again with R1 as the judge.

Each check was first shown to fail on planted faults: a changed weight byte, a changed rotary base, removed attention biases, swapped output rows, a changed or removed tokenizer merge, and a sum whose order changes with the number of threads. A check that a planted fault passes would not be measuring anything.

## The same decisions with 32-bit weights

On all four f32 files, R1 at both sizes and R2 and R3 at the 0.5B, every token and every decision equalled the reference's on 18,067 judgments and 3,393 requests. The largest score difference on any of them was 0.000052. With 32-bit weights, the three runtimes make the reference's decisions.

Accuracy followed. Every runtime reached 96.29% on the 0.5B against the GPU judge's 96.32%. R1 reached 98.17% on the 1.5B, equal to the reference and 0.12 point above the GPU judge's 98.05%, which runs in bfloat16.

## Nearly the same with 8-bit weights

The q8 files are about a quarter of the size of the f32 files. With them, every token still equalled the reference's, and accuracy stayed within the 0.5-point bar in every runtime: 96.20% to 96.29% for the 0.5B and 98.05% to 98.11% for the 1.5B, against 96.32% and 98.05% on the GPU.

The decision differed from the reference's on 2 to 5 of the 3,393 requests, depending on the runtime and size. Each runtime adds its 8-bit products in its own order, and on those few requests the scores moved enough to change the decision. Across all 17 such cases, on 9 different requests, the runtime's decision matched the written truth 7 times and the reference's 7 times. R3 met its bar of 99.9% of decisions; R1 and R2 did not meet the bar of every decision.

![Figure. One weights file, three runtimes, no framework. The weights file, 0.5B or 1.5B in f32 or q8, is read by R1, a 39,992-byte static binary with no C library; by R2, a 103,345-byte WebAssembly module run in Node and Chrome; and by R3, R2's module with WebGL2 shaders in Chrome on the laptop GPU. Each is checked against the reference for the same tokens, scores and decisions, against the GPU judge for held-out accuracy and time, and against itself for the same bytes.](system-one-native-runtimes/fig_runtimes.webp)

## Byte for byte, every time

All ten runtime files repeated: 0 differences in 27,000 comparisons of the bytes a runtime writes for a prompt. R1 wrote the same bytes at 1, 4 and 16 threads and on a second run. R2 wrote the same bytes twice in Node and once in Chrome, and R3 the same bytes twice in one page and against its full pass.

R1 splits its work between threads by output rows, so every sum is computed by one thread in one order. The number of threads changes how fast a score is computed, never what it is.

## What it costs: time

With 8-bit weights at 16 threads, R1 took a median of 2.11 s per request for the 0.5B against the GPU judge's 0.12 s, and 7.65 s for the 1.5B against 0.31 s: 17 and 24 times as long. R3 in three Chrome pages took 8.61 to 22.4 s, 71 to 74 times the GPU judge, and R2 in eight Node processes 32.5 to 111.2 s. A request asks one question for each admitted capability, so each time covers several judgments.

The bar for R1 was the GPU judge's median, and R1 did not reach it. Every runtime computes the decisions off the GPU; on this laptop, none does so at the GPU judge's speed.

## Inside Brain API and Agentium DB

R1 then took the GPU judge's place in Agentium DB's evaluation, with the 1.5B in q8. All 3,393 decision records written through Agentium DB were byte-identical to Brain API's own, all 3,393 were replayed from the ledger with the model stopped, and under nine planted failures 0 of 180 requests ran, each recorded with its own cause. Accuracy through Agentium DB was 98.11%, the same as R1's own pass, and Agentium DB added a median of 14.9 ms to each decision.

The judge changed from PyTorch on a GPU to a 40 KB binary on a CPU, and the evaluation's three checks held.

## Limits

- **One machine.** Every run was on one laptop. GPU floating-point arithmetic is not specified to the bit, so R3's results hold for that GPU, driver and browser.
- **Generated requests.** The held-out requests come from four dataset families System One never saw in training, generated with their truth fixed in advance, as described on model.brainapi.org.
- **Not measured.** R1 on a server CPU, the 1.5B in f32 in WebAssembly and WebGL, and R2 in Chrome beyond the 1,000-judgement sample used for repeatability.

![The card for this article: the title, the three runtimes, Assembly, WebAssembly and WebGL, each in a card of its own, and the result in plain words: with full-precision weights, the reference's decision on every request, and the same bytes on every repeat.](system-one-native-runtimes/banner_16x9_.webp)

## What the framing enables

Reducing a trained judge to a weights file and a few kilobytes of code makes its judgments check-able the way the decisions they inform are checked: compute again, compare the bytes. With 32-bit weights the three runtimes make the reference's decisions on every request and repeat to the byte, so a recorded judgement can be recomputed on a CPU or in a browser from the weights file alone.

## References

### The system

- System One, Brain API's trained judgment model. <https://model.brainapi.org>
- A. Chernov, "Brain API: An Intent-Aware Control Plane for Policy-Governed Agentic Systems," arXiv: 2609.21299, 2026. <https://arxiv.org/abs/2609.21299>
- Agentium DB. <https://agentiumdb.org>

### The runtimes and the model

- llm.asm, the idea of model inference in NASM. <https://github.com/alesha-pro/llm.asm>
- Qwen Team, "Qwen2.5 Technical Report," arXiv:2412.15115, 2024. <https://arxiv.org/abs/2412.15115>
- NASM, the Netwide Assembler. <https://www.nasm.us>
- WebAssembly Core Specification. <https://webassembly.github.io/spec/core/>
- WebGL 2.0 Specification, Khronos Group. <https://registry.khronos.org/webgl/specs/latest/2.0/>

Every link above was checked on 2026-12-16.

#AgenticAI #AIGovernance #WebAssembly #WebGL #Assembly #NASM #Rust #LLM #EdgeAI #Reproducibility #AgenticDatasets #BrainAPI

---

<small>© 2026 Alexander Chernov. All rights reserved. First published on [LinkedIn](https://www.linkedin.com/pulse/same-decisions-assembly-webassembly-webgl-alexander-chernov-bnsec/), which remains the canonical version; this page is a reprint by the author.</small>
