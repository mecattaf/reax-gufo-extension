# REAX 1.4 benchmarks (reax 0.1.3)

The registry benchmark of `reax` 0.1.3 for the model `reax-1.4`: Gufo's
`model-bench` (`tools/bench/model-bench.py`) over HTTP (`/v1/systemone`), on
one Strix Halo (gfx1151) host. The results are in
[benchmarks.json](benchmarks.json), the configuration in
[artifacts/bench.json](artifacts/bench.json) and the answers to the standard
examples in [samples/](samples/).

- **Gufo:** v0.46.0 (`bfb658d4fc406042e2bac270613df935a41678f9`), built with
  Nix with this extension as a module.
- **Extension:** `reax=0.1.3@c4538becd95feac341a6069a6475feba47bfa3d6`. The
  release commit differs from it only in the benchmarks files,
  `artifacts/bench.json`, `samples/` and this Markdown.
- **Host:** AMD Ryzen AI MAX+ 395 with Radeon 8060S (gfx1151, 40 CUs), 125 GiB
  LPDDR5X unified memory, Linux 7.4.0, ROCm 10.1.0.
- **Server:** `gufo serve decision --model <directory>` with its default
  options.
- **Weights:** the official `decisionmodels/REAX-1.4` files pinned in
  `models.lock.json`, installed with `gufo model install reax-1.4`. Utopia and
  D3-Ultra are quantized to Q8_0 at load; Karpo uses its NVFP4 weights.
- **Date:** all tables ran on 2026-12-31, one at a time, with no other Gufo or
  llama.cpp server running and no model download in progress. The host also
  ran other jobs on the CPU.

## What was measured

Requests are the canonical decision requests of Gufo's `model-bench` (a ticket
text of 32, 512 or 4,096 words and 1 or 16 `noul`, `choice` and `score`
questions, a different ticket number in each request), one at a time, median of
10 after 1 warm-up. REAX answers every question of a request in one pass of the
three members.

<!-- bench:requests -->
| Workload | Words per input | Questions per request | Median request (ms) | Decisions (decisions/s) |
| --- | ---: | ---: | ---: | ---: |
| text | 32 | 1 | 1,478.45 | 0.7 |
| text | 512 | 1 | 4,181.09 | 0.2 |
| text | 4,096 | 1 | 26,315.62 | 0.0 |
| text | 512 | 16 | 10,769.95 | 1.5 |
| image | 32 | 1 | N/A | N/A |
| audio | 32 | 1 | N/A | N/A |
<!-- /bench -->

Loading is cold: the file cache was dropped before the launch, and readiness is
HTTP 200 on `/ready`, which the server answers once the members are loaded.

<!-- bench:loading -->
| Variant | Ready (s) |
| --- | ---: |
| Official release files (Q8_0 and NVFP4 members) | 32.45 |
<!-- /bench -->

Memory is the device-global peak of the server over three rounds of the longest
text request (4,096 words, 1 question) and the 16-question request, minus the
use before the server started.

<!-- bench:memory -->
| Workload | Peak device memory (GiB) |
| --- | ---: |
| text | 82.11 |
| image | N/A |
| audio | N/A |
<!-- /bench -->

## What was not measured

- Input-token rates: REAX's answers carry no `usage.input_tokens`, so the
  tokens of a request are unknown and none were estimated.
  `model-bench` stops when that field is missing, so the runs used its own
  decision runner with that one check removed and no token rate recorded; the
  requests, timing, examples, loading and memory code were unchanged.
- The 4,096-word row's rate rounds to 0.0 in the table; it is about 0.04
  decisions/s.
- Image and audio requests: the model takes text only; both points are marked
  unsupported, and the driver sent each once: the server must refuse it or
  ignore the picture or recording.
- Concurrency: Gufo serializes the calls of a decision model, so there is no
  concurrency axis.
- Accuracy: none is reported here ([QUALITY.md](QUALITY.md) has the model's
  quality measurements, from version 0.1.0). The standard examples are in
  `samples/` as the server answered them; no custom examples were added.
- Longer contexts: the server ran with its default context of 8,192 tokens, so
  the longest request is the 4,096-word text; the Gemma members take up to
  32,768 tokens with `--context`, which was not run.
