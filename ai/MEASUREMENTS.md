# MEASUREMENTS

Source of truth for throughput numbers on these two machines. `AGENTS.md` keeps the rules
and operating instructions; this file keeps the current numbers. Harness:
[amidg/llm-benchmarking](https://github.com/amidg/llm-benchmarking). The qwen4 context sweep
raw data is `llm-benchmarking/ctx-sweep-20261205/gateway.json`. Older evaluations and the
rejected-option record are archived in the Obsidian vault: `Laptop Tuning/Strata Tuning.md`
(Historical references).

| column | meaning |
|---|---|
| Model / config | model and the flags needed to interpret the number (quant, N, ubatch, context window, MTP) |
| Engine | `strata` (desktop CUDA), `strata (HIP)` (desktop AMD), `strata-poly` (laptop, removed), `llama.cpp` (llama-swap), `whisper.cpp` (ASR) |
| Context | prompt tokens actually read; `~6.5K` is the `llmbench.py perf` default, `~8.6K` the 280-line perf prompt at a 262K window; longctx rows show the real count |
| Prefill | prompt tokens/s |
| Time | prompt-read seconds, where recorded |
| Deep decode | tok/s continuing from the long prompt — the number that matters for an agent turn |
| Shallow decode | tok/s from a fresh short prompt (`tg128`-equivalent) |
| MTP acc | draft acceptance, shallow/deep; `—/77%` means only deep was recorded |
| Date / notes | measurement date plus VRAM, capability and caveat qualifiers |

Only compare rows measured in the same session: absolute throughput drifts 20-30% with
load and thermals. `—` means the field was not recorded, not zero.

## Laptop

| Model / config | Engine | Context | Prefill | Time | Deep decode | Shallow decode | MTP acc | Date / notes |
|---|---|---:|---:|---:|---:|---:|---:|---|
| `gemma-4-26b-a4b` (MTP, vision, 131K, N=27) | llama.cpp (llama-swap, RTX 5070) | ~6.5K | 1358 t/s | — | 35.0 | 34.8 | 62%/75% | 2026-10-18 — on-demand since; 6974 MiB at load, 7418 MiB after real 1280px image; tools/quality 4/4 |
| `gemma-4-e4b` (MTP, vision, qat, q8_0 KV) | llama.cpp (llama-swap, RTX 5070) | ~6.5K | 3114 t/s | — | 134.8 | 143.5 | 50%/66% | 2026-10-18 — 7432 MiB; tools/quality 4/4 |
| `gemma-4-e4b` (QAT Q4_K_XL, own projector, q8_0 KV) | llama.cpp (RTX 5070) | ~6.5K | 3275 t/s | — | 110-112 | — | 51%/70% | 2026-08-25 — standalone QAT measurement; 7432 MiB total |
| `lfm3-omni-2b` Q8_0 (audio+vision, 32K) | llama.cpp (llama-swap, Arc iGPU) | 30.2K | 1778 t/s | — | 34.0 (27.6 @30.2K) | — | — | 2026-12-04 — on request, ttl 600; ~3.4 GiB Arc + 0.45 GiB host |
| `gemma-4-e2b` (32K, Q4_K_M, f16 KV) | llama.cpp (llama-swap, Arc iGPU) | ~6.5K | 713 t/s | — | 14.4 | 17.4 | — | 2026-12-04 — on request, ttl 600; ~3.5 GB while loaded |
| `embeddinggemma-2` | llama.cpp (Arc iGPU) | — | — | — | — | — | — | 2026-12-04 — embeddings only, ~3.5 GB RAM; no throughput figure |
| `qwen4-35b-a3b-laptop` (UD-IQ4_XS, laptop-local `strata_nvda`) | strata (CUDA) | 4K (4,105) | 1776.4 t/s | 2.3 s | 85.4 | 85.8 | —/79% | 2026-12-05 — ctx-sweep via laptop gateway; 256 gen tokens; 4K control 1850.4 t/s / 82.3 deep |
| `qwen4-35b-a3b-laptop` (UD-IQ4_XS, laptop-local `strata_nvda`) | strata (CUDA) | 8K (8,204) | 1855.6 t/s | 4.4 s | 84.5 | 83.2 | —/81% | 2026-12-05 — ctx-sweep, cache_n=0 |
| `qwen4-35b-a3b-laptop` (UD-IQ4_XS, laptop-local `strata_nvda`) | strata (CUDA) | 16K (16,152) | 1880.5 t/s | 8.6 s | 89.4 | 88.2 | —/75% | 2026-12-05 — ctx-sweep peak prefill |
| `qwen4-35b-a3b-laptop` (UD-IQ4_XS, laptop-local `strata_nvda`) | strata (CUDA) | 32K (32,260) | 1863.9 t/s | 17.3 s | 88.6 | 85.9 | —/85% | 2026-12-05 — ctx-sweep, cache_n=0 |
| `qwen4-35b-a3b-laptop` (UD-IQ4_XS, laptop-local `strata_nvda`) | strata (CUDA) | 64K (65,302) | 1825.9 t/s | 35.8 s | 78.3 | 85.3 | —/67% | 2026-12-05 — ctx-sweep, cache_n=0 |
| `qwen4-35b-a3b-laptop` (UD-IQ4_XS, laptop-local `strata_nvda`) | strata (CUDA) | 128K (131,399) | 1744.7 t/s | 75.3 s | 76.6 | 89.8 | —/76% | 2026-12-05 — ctx-sweep, cache_n=0 |
| `qwen4-35b-a3b-laptop` (UD-IQ4_XS, laptop-local `strata_nvda`) | strata (CUDA) | 256K (263,551) | 1607.8 t/s | 163.9 s | 70.4 | 85.4 | —/62% | 2026-12-05 — ctx-sweep, cache_n=0 |
| `qwen4-35b-a3b-laptop` (UD-IQ4_XS, laptop-local `strata_nvda`) | strata (CUDA) | 500K (499,764) | 1392.5 t/s | 358.9 s | 69.3 | 85.2 | —/73% | 2026-12-05 — one 511K trial discarded; cache_n=0 |
| `qwen4-35b-a3b-laptop` (GSQ-RCO-IQ3_S, eGPU RTX 5070 Ti over TB5) | strata (CUDA) | 4K (4,106) | 2509.6 t/s | 1.6 s | 234.2 | 223.9 | —/58% | 2026-12-21 — ctx-sweep, 256 gen tokens, cache_n=0; 99.3% expert-cache hit; control 4K 2381.3 t/s / 267.5 deep |
| `qwen4-35b-a3b-laptop` (GSQ-RCO-IQ3_S, eGPU RTX 5070 Ti over TB5) | strata (CUDA) | 8K (8,205) | 2913.7 t/s | 2.8 s | 214.0 | 236.4 | —/78% | 2026-12-21 — ctx-sweep, cache_n=0; 99.3% expert-cache hit |
| `qwen4-35b-a3b-laptop` (GSQ-RCO-IQ3_S, eGPU RTX 5070 Ti over TB5) | strata (CUDA) | 16K (16,154) | 3175.5 t/s | 5.1 s | 216.0 | 231.9 | —/86% | 2026-12-21 — ctx-sweep, cache_n=0; 99.3% expert-cache hit |
| `qwen4-35b-a3b-laptop` (GSQ-RCO-IQ3_S, eGPU RTX 5070 Ti over TB5) | strata (CUDA) | 32K (32,262) | 3224.4 t/s | 10.0 s | 221.5 | 231.6 | —/65% | 2026-12-21 — ctx-sweep, cache_n=0; 99.5% expert-cache hit |
| `qwen4-35b-a3b-laptop` (GSQ-RCO-IQ3_S, eGPU RTX 5070 Ti over TB5) | strata (CUDA) | 64K (65,302) | 3206.5 t/s | 20.4 s | 217.0 | 237.1 | —/73% | 2026-12-21 — ctx-sweep, cache_n=0; 99.6% expert-cache hit |
| `qwen4-35b-a3b-laptop` (GSQ-RCO-IQ3_S, eGPU RTX 5070 Ti over TB5) | strata (CUDA) | 128K (131,398) | 2952.2 t/s | 44.5 s | 199.7 | 226.4 | —/68% | 2026-12-21 — ctx-sweep, cache_n=0; 99.7% expert-cache hit |
| `qwen4-35b-a3b-laptop` (GSQ-RCO-IQ3_S, eGPU RTX 5070 Ti over TB5) | strata (CUDA) | 256K (263,577) | 2623.7 t/s | 100.5 s | 188.2 | 242.4 | —/63% | 2026-12-21 — ctx-sweep, cache_n=0; 99.4% expert-cache hit |
| `qwen4-35b-a3b-laptop` (GSQ-RCO-IQ3_S, eGPU RTX 5070 Ti over TB5) | strata (CUDA) | 500K (499,763) | 2136.2 t/s | 234.0 s | 171.1 | 239.4 | —/84% | 2026-12-21 — ctx-sweep, cache_n=0; 99.7% expert-cache hit; raw `llm-benchmarking/ctx-sweep-20261221-egpu/gateway.json` |
| `qwen4-35b-a3b-laptop` (GSQ-RCO-IQ3_S, laptop internal RTX 5070, GPU=0) | strata (CUDA) | 4K (4,105) | 1902.3 t/s | 2.2 s | 61.5 | 62.7 | —/64% | 2026-12-21 — ctx-sweep, 256 gen tokens, cache_n=0; 92.0% expert-cache hit (+18.7% over PCIe); control 4K 1760.4 t/s / 61.1 deep |
| `qwen4-35b-a3b-laptop` (GSQ-RCO-IQ3_S, laptop internal RTX 5070, GPU=0) | strata (CUDA) | 8K (8,206) | 1794.1 t/s | 4.6 s | 61.5 | 60.4 | —/81% | 2026-12-21 — ctx-sweep, cache_n=0; 89.6% expert-cache hit (+23.7% over PCIe) |
| `qwen4-35b-a3b-laptop` (GSQ-RCO-IQ3_S, laptop internal RTX 5070, GPU=0) | strata (CUDA) | 16K (16,156) | 1937.4 t/s | 8.3 s | 52.1 | 63.7 | —/85% | 2026-12-21 — ctx-sweep, cache_n=0; 88.7% expert-cache hit (+26.5% over PCIe) |
| `qwen4-35b-a3b-laptop` (GSQ-RCO-IQ3_S, laptop internal RTX 5070, GPU=0) | strata (CUDA) | 32K (32,259) | 1957.0 t/s | 16.5 s | 46.6 | 62.5 | —/71% | 2026-12-21 — ctx-sweep, cache_n=0; 90.2% expert-cache hit (+22.3% over PCIe) |
| `qwen4-35b-a3b-laptop` (GSQ-RCO-IQ3_S, laptop internal RTX 5070, GPU=0) | strata (CUDA) | 64K (65,304) | 1906.5 t/s | 34.3 s | 41.5 | 65.5 | —/65% | 2026-12-21 — ctx-sweep, cache_n=0; 90.1% expert-cache hit (+22.5% over PCIe) |
| `qwen4-35b-a3b-laptop` (GSQ-RCO-IQ3_S, laptop internal RTX 5070, GPU=0) | strata (CUDA) | 128K (131,396) | 1802.0 t/s | 72.9 s | 41.4 | 69.2 | —/67% | 2026-12-21 — ctx-sweep, cache_n=0; 89.1% expert-cache hit (+26.1% over PCIe) |
| `qwen4-35b-a3b-laptop` (GSQ-RCO-IQ3_S, laptop internal RTX 5070, GPU=0) | strata (CUDA) | 256K (263,547) | 1660.2 t/s | 158.7 s | 41.2 | 75.1 | —/68% | 2026-12-21 — ctx-sweep, cache_n=0; 88.9% expert-cache hit (+27.3% over PCIe) |
| `qwen4-35b-a3b-laptop` (GSQ-RCO-IQ3_S, laptop internal RTX 5070, GPU=0) | strata (CUDA) | 500K (499,762) | 1379.5 t/s | 362.3 s | 37.8 | 67.5 | —/76% | 2026-12-21 — ctx-sweep, cache_n=0; 91.2% expert-cache hit (+21.0% over PCIe); raw `llm-benchmarking/ctx-sweep-20261221-internal/gateway.json` |
| `qwen4-35b-a3b-laptop` (GSQ-RCO-IQ3_S, internal RTX 5070, GPU=0, Strata 0.2.29 / q4-lite 0.1.79) | strata (CUDA) | 4K (4,105) | 1708.2 t/s | 2.4 s | 61.0 | 60.7 | —/72% | 2026-12-21 — repeat sweep, 256 gen, cache_n=0; 90.3–93.5% expert-cache hit, 14.6–23.1% PCIe share; control 4K 1751.8 t/s / 62.4 deep; link sampled Gen 5 x8 under load; raw `llm-benchmarking/ctx-sweep-20261221-internal-rerun/gateway.json` |
| `qwen4-35b-a3b-laptop` (GSQ-RCO-IQ3_S, internal RTX 5070, GPU=0, Strata 0.2.29 / q4-lite 0.1.79) | strata (CUDA) | 8K (8,206) | 1838.4 t/s | 4.5 s | 52.6 | 54.8 | —/74% | 2026-12-21 — repeat sweep, cache_n=0; link sampled Gen 5 x8 under load |
| `qwen4-35b-a3b-laptop` (GSQ-RCO-IQ3_S, internal RTX 5070, GPU=0, Strata 0.2.29 / q4-lite 0.1.79) | strata (CUDA) | 16K (16,156) | 1885.7 t/s | 8.6 s | 39.1 | 44.3 | —/74% | 2026-12-21 — repeat sweep, cache_n=0; link sampled Gen 5 x8 under load |
| `qwen4-35b-a3b-laptop` (GSQ-RCO-IQ3_S, internal RTX 5070, GPU=0, Strata 0.2.29 / q4-lite 0.1.79) | strata (CUDA) | 32K (32,259) | 1941.4 t/s | 16.6 s | 26.0 | 52.5 | —/83% | 2026-12-21 — repeat sweep, cache_n=0; link sampled Gen 5 x8 under load |
| `qwen4-35b-a3b-laptop` (GSQ-RCO-IQ3_S, internal RTX 5070, GPU=0, Strata 0.2.29 / q4-lite 0.1.79) | strata (CUDA) | 64K (65,304) | 1932.0 t/s | 33.8 s | 23.0 | 55.5 | —/94% | 2026-12-21 — repeat sweep, cache_n=0; link sampled Gen 5 x8 under load |
| `qwen4-35b-a3b-laptop` (GSQ-RCO-IQ3_S, internal RTX 5070, GPU=0, Strata 0.2.29 / q4-lite 0.1.79) | strata (CUDA) | 128K (131,396) | 1839.8 t/s | 71.4 s | 27.7 | 51.0 | —/55% | 2026-12-21 — repeat sweep, cache_n=0; link sampled Gen 5 x8 under load |
| `qwen4-35b-a3b-laptop` (GSQ-RCO-IQ3_S, internal RTX 5070, GPU=0, Strata 0.2.29 / q4-lite 0.1.79) | strata (CUDA) | 256K (263,547) | 1671.2 t/s | 157.7 s | 39.6 | 68.1 | —/62% | 2026-12-21 — repeat sweep, cache_n=0; link sampled Gen 5 x8 under load |
| `qwen4-35b-a3b-laptop` (GSQ-RCO-IQ3_S, internal RTX 5070, GPU=0, Strata 0.2.29 / q4-lite 0.1.79) | strata (CUDA) | 500K (499,762) | 1357.3 t/s | 368.4 s | 37.1 | 65.9 | —/79% | 2026-12-21 — repeat sweep, cache_n=0; 88.5–90.8% expert-cache hit, 18.6–24.7% PCIe share; raw `llm-benchmarking/ctx-sweep-20261221-internal-rerun/gateway.json` |
| `qwen4-35b-a3b-laptop` (GSQ-RCO-IQ3_S, internal RTX 5070, GPU=0, Strata 0.2.37 / q4-lite 0.1.89) | strata (CUDA) | 4K (4,106) | 2253.4 t/s | 1.8 s | 55.5 | 24.6 | —/62% | 2026-12-21 — ctx-sweep, 256 gen, cache_n=0; 99.9% expert-cache hit, 26.6% PCIe share, `pcie_frac=1.00`; control 4K 2011.7 t/s / 55.9 deep; raw `llm-benchmarking/ctx-sweep-20261221-internal-0.2.37/gateway.json` |
| `qwen4-35b-a3b-laptop` (GSQ-RCO-IQ3_S, internal RTX 5070, GPU=0, Strata 0.2.37 / q4-lite 0.1.89) | strata (CUDA) | 8K (8,206) | 2554.0 t/s | 2.9 s | 51.3 | 50.3 | —/67% | 2026-12-21 — ctx-sweep, cache_n=0; link sampled Gen 5 x8 under load |
| `qwen4-35b-a3b-laptop` (GSQ-RCO-IQ3_S, internal RTX 5070, GPU=0, Strata 0.2.37 / q4-lite 0.1.89) | strata (CUDA) | 16K (16,157) | 2689.7 t/s | 6.0 s | 50.6 | 50.5 | —/73% | 2026-12-21 — ctx-sweep, cache_n=0; link sampled Gen 5 x8 under load |
| `qwen4-35b-a3b-laptop` (GSQ-RCO-IQ3_S, internal RTX 5070, GPU=0, Strata 0.2.37 / q4-lite 0.1.89) | strata (CUDA) | 32K (32,262) | 2722.5 t/s | 11.8 s | 50.6 | 49.8 | —/89% | 2026-12-21 — ctx-sweep, cache_n=0; link sampled Gen 5 x8 under load |
| `qwen4-35b-a3b-laptop` (GSQ-RCO-IQ3_S, internal RTX 5070, GPU=0, Strata 0.2.37 / q4-lite 0.1.89) | strata (CUDA) | 64K (65,306) | 2705.5 t/s | 24.1 s | 51.2 | 47.9 | —/70% | 2026-12-21 — ctx-sweep, cache_n=0; link sampled Gen 5 x8 under load |
| `qwen4-35b-a3b-laptop` (GSQ-RCO-IQ3_S, internal RTX 5070, GPU=0, Strata 0.2.37 / q4-lite 0.1.89) | strata (CUDA) | 128K (131,402) | 2544.7 t/s | 51.6 s | 37.0 | 40.0 | —/72% | 2026-12-21 — ctx-sweep, cache_n=0; link sampled Gen 5 x8 under load |
| `qwen4-35b-a3b-laptop` (GSQ-RCO-IQ3_S, internal RTX 5070, GPU=0, Strata 0.2.37 / q4-lite 0.1.89) | strata (CUDA) | 256K (263,575) | 2340.0 t/s | 112.6 s | 25.9 | 31.5 | —/67% | 2026-12-21 — ctx-sweep, cache_n=0; 94.1% expert-cache hit, 44.6% PCIe share; link sampled Gen 5 x8 under load |
| `qwen4-35b-a3b-laptop` (GSQ-RCO-IQ3_S, internal RTX 5070, GPU=0, Strata 0.2.37 / q4-lite 0.1.89) | strata (CUDA) | 500K (499,763) | 1959.1 t/s | 255.1 s | 35.8 | 37.4 | —/83% | 2026-12-21 — ctx-sweep, cache_n=0; 99.5% expert-cache hit, 58% PCIe share; raw `llm-benchmarking/ctx-sweep-20261221-internal-0.2.37/gateway.json` |
| `qwen4-35b-a3b-laptop` (GSQ-RCO-IQ3_S, internal RTX 5070, tandem.cpp b22c7816, K8V4 q8_0/q4_0, 270336 ctx, -ngl 16 -b 1024 -ub 512 -cmoe --moe-cache-mib 512 -t 6) | tandem.cpp (CUDA) | 4K (4,105) | 376.4 t/s | 10.9 s | 15.9 | 15.4 | 50%/64% | 2026-12-22 — ctx-sweep, 256 gen, cache_n=0; control 4K 406.5 t/s / 17.1 deep; raw `llm-benchmarking/ctx-sweep-20261222-tandem-internal-262k-k8v4/gateway.json` |
| `qwen4-35b-a3b-laptop` (GSQ-RCO-IQ3_S, internal RTX 5070, tandem.cpp b22c7816, K8V4 q8_0/q4_0, 270336 ctx, -ngl 16 -b 1024 -ub 512 -cmoe --moe-cache-mib 512 -t 6) | tandem.cpp (CUDA) | 8K (8,199) | 411.2 t/s | 19.9 s | 16.6 | 16.5 | 50%/63% | 2026-12-22 — ctx-sweep, cache_n=0 |
| `qwen4-35b-a3b-laptop` (GSQ-RCO-IQ3_S, internal RTX 5070, tandem.cpp b22c7816, K8V4 q8_0/q4_0, 270336 ctx, -ngl 16 -b 1024 -ub 512 -cmoe --moe-cache-mib 512 -t 6) | tandem.cpp (CUDA) | 16K (16,157) | 411.8 t/s | 39.2 s | 15.6 | 16.5 | 52%/66% | 2026-12-22 — ctx-sweep, cache_n=0 |
| `qwen4-35b-a3b-laptop` (GSQ-RCO-IQ3_S, internal RTX 5070, tandem.cpp b22c7816, K8V4 q8_0/q4_0, 270336 ctx, -ngl 16 -b 1024 -ub 512 -cmoe --moe-cache-mib 512 -t 6) | tandem.cpp (CUDA) | 32K (32,258) | 411.3 t/s | 78.4 s | 13.9 | 16.3 | 51%/64% | 2026-12-22 — ctx-sweep, cache_n=0 |
| `qwen4-35b-a3b-laptop` (GSQ-RCO-IQ3_S, internal RTX 5070, tandem.cpp b22c7816, K8V4 q8_0/q4_0, 270336 ctx, -ngl 16 -b 1024 -ub 512 -cmoe --moe-cache-mib 512 -t 6) | tandem.cpp (CUDA) | 64K (65,304) | 413.8 t/s | 157.8 s | 13.5 | 16.6 | 50%/66% | 2026-12-22 — ctx-sweep, cache_n=0 |
| `qwen4-35b-a3b-laptop` (GSQ-RCO-IQ3_S, internal RTX 5070, tandem.cpp b22c7816, K8V4 q8_0/q4_0, 270336 ctx, -ngl 16 -b 1024 -ub 512 -cmoe --moe-cache-mib 512 -t 6) | tandem.cpp (CUDA) | 128K (131,402) | 405.1 t/s | 324.4 s | 10.4 | 16.5 | 49%/64% | 2026-12-22 — ctx-sweep, cache_n=0 |
| `qwen4-35b-a3b-laptop` (GSQ-RCO-IQ3_S, internal RTX 5070, tandem.cpp b22c7816, K8V4 q8_0/q4_0, 270336 ctx, -ngl 16 -b 1024 -ub 512 -cmoe --moe-cache-mib 512 -t 6) | tandem.cpp (CUDA) | 256K (263,549) | 387.5 t/s | 680.2 s | 8.2 | 15.5 | 51%/76% | 2026-12-22 — ctx-sweep, 256 gen, cache_n=0; raw `llm-benchmarking/ctx-sweep-20261222-tandem-internal-262k-row/gateway.json` |
| `qwen4-35b-a3b-laptop` (GSQ-RCO-IQ3_S, internal RTX 5070, GPU=0, Strata 0.2.29 / q4-lite 0.1.79, same-session control) | strata (CUDA) | 4K (4,103) | 1738.0 t/s | 2.4 s | 61.9 | 61.7 | 56%/70% | 2026-12-22 — ctx-sweep, 256 gen, cache_n=0; control 4K 1640.4 t/s / 63.8 deep; raw `llm-benchmarking/ctx-sweep-20261222-strata-control/gateway.json` |
| `qwen4-35b-a3b-laptop` (GSQ-RCO-IQ3_S, internal RTX 5070, GPU=0, Strata 0.2.29 / q4-lite 0.1.79, same-session control) | strata (CUDA) | 8K (8,203) | 1798.9 t/s | 4.6 s | 60.8 | 62.9 | 63%/79% | 2026-12-22 — ctx-sweep, cache_n=0 |
| `qwen4-35b-a3b-laptop` (GSQ-RCO-IQ3_S, internal RTX 5070, GPU=0, Strata 0.2.29 / q4-lite 0.1.79, same-session control) | strata (CUDA) | 16K (16,155) | 1889.7 t/s | 8.5 s | 45.5 | 61.2 | 59%/68% | 2026-12-22 — ctx-sweep, cache_n=0 |
| `qwen4-35b-a3b-laptop` (GSQ-RCO-IQ3_S, internal RTX 5070, GPU=0, Strata 0.2.29 / q4-lite 0.1.79, same-session control) | strata (CUDA) | 32K (32,262) | 1923.7 t/s | 16.8 s | 41.3 | 61.7 | 54%/66% | 2026-12-22 — ctx-sweep, cache_n=0 |
| `qwen4-35b-a3b-laptop` (GSQ-RCO-IQ3_S, internal RTX 5070, GPU=0, Strata 0.2.29 / q4-lite 0.1.79, same-session control) | strata (CUDA) | 64K (65,303) | 1885.3 t/s | 34.6 s | 33.4 | 60.6 | 58%/77% | 2026-12-22 — ctx-sweep, cache_n=0 |
| `qwen4-35b-a3b-laptop` (GSQ-RCO-IQ3_S, internal RTX 5070, GPU=0, Strata 0.2.29 / q4-lite 0.1.79, same-session control) | strata (CUDA) | 128K (131,399) | 1797.0 t/s | 73.1 s | 37.7 | 66.0 | 65%/63% | 2026-12-22 — ctx-sweep, cache_n=0 |
| `qwen4-35b-a3b-laptop` (GSQ-RCO-IQ3_S, internal RTX 5070, GPU=0, Strata 0.2.29 / q4-lite 0.1.79, same-session control) | strata (CUDA) | 256K (263,577) | 1653.5 t/s | 159.4 s | 37.3 | 64.5 | 61%/66% | 2026-12-22 — ctx-sweep, cache_n=0 |
| `qwen4-35b-a3b-laptop` (STQ-3.000bpw-16GB, eGPU RTX 5070 Ti over TB5, GPU=1, kv=int8, ple-io=direct, 524288 ctx, vision=dynamic) | basalt (CUDA 0.10.0) | 4K (4,106) | 5424.8 t/s | 0.8 s | 228.7 | 240.9 | —/52% | 2026-12-22 — ctx-sweep, 256 gen, cache_n=0; different quant from Strata GSQ-RCO-IQ3_S rows; control 4K 5148.0 t/s / 219.0 deep |
| `qwen4-35b-a3b-laptop` (STQ-3.000bpw-16GB, eGPU RTX 5070 Ti over TB5, GPU=1, kv=int8, ple-io=direct, 524288 ctx, vision=dynamic) | basalt (CUDA 0.10.0) | 8K (8,205) | 7339.7 t/s | 1.1 s | 238.6 | 236.3 | —/74% | 2026-12-22 — ctx-sweep, cache_n=0 |
| `qwen4-35b-a3b-laptop` (STQ-3.000bpw-16GB, eGPU RTX 5070 Ti over TB5, GPU=1, kv=int8, ple-io=direct, 524288 ctx, vision=dynamic) | basalt (CUDA 0.10.0) | 16K (16,158) | 9227.9 t/s | 1.8 s | 141.6 | 236.3 | —/50% | 2026-12-22 — ctx-sweep, cache_n=0 |
| `qwen4-35b-a3b-laptop` (STQ-3.000bpw-16GB, eGPU RTX 5070 Ti over TB5, GPU=1, kv=int8, ple-io=direct, 524288 ctx, vision=dynamic) | basalt (CUDA 0.10.0) | 32K (32,260) | 9488.2 t/s | 3.4 s | 46.3 | 284.7 | —/73% | 2026-12-22 — ctx-sweep, cache_n=0 |
| `qwen4-35b-a3b-laptop` (STQ-3.000bpw-16GB, eGPU RTX 5070 Ti over TB5, GPU=1, kv=int8, ple-io=direct, 524288 ctx, vision=dynamic) | basalt (CUDA 0.10.0) | 64K (65,304) | 8591.8 t/s | 7.6 s | 96.2 | 227.2 | —/68% | 2026-12-22 — ctx-sweep, cache_n=0 |
| `qwen4-35b-a3b-laptop` (STQ-3.000bpw-16GB, eGPU RTX 5070 Ti over TB5, GPU=1, kv=int8, ple-io=direct, 524288 ctx, vision=dynamic) | basalt (CUDA 0.10.0) | 128K (131,396) | 8759.5 t/s | 15.0 s | 76.4 | 297.4 | —/49% | 2026-12-22 — ctx-sweep, cache_n=0 |
| `qwen4-35b-a3b-laptop` (STQ-3.000bpw-16GB, eGPU RTX 5070 Ti over TB5, GPU=1, kv=int8, ple-io=direct, 524288 ctx, vision=dynamic) | basalt (CUDA 0.10.0) | 262K (263,574) | 8620.7 t/s | 30.6 s | 48.3 | 277.8 | —/58% | 2026-12-22 — ctx-sweep, cache_n=0 |
| `qwen4-35b-a3b-laptop` (STQ-3.000bpw-16GB, eGPU RTX 5070 Ti over TB5, GPU=1, kv=int8, ple-io=direct, 524288 ctx, vision=dynamic) | basalt (CUDA 0.10.0) | 500K (499,764) | 7294.2 t/s | 68.5 s | 48.0 | 179.1 | —/58% | 2026-12-22 — ctx-sweep, cache_n=0; raw `llm-benchmarking/ctx-sweep-20261222-basalt-stq3-egpu/gateway.json` |

## Image generation — laptop eGPU

| model / config | engine | size / steps | time | VRAM peak | date / notes |
|---|---|---:|---:|---:|---|
| `qwen-image-2.1-turbo` (unsloth Q8_0 GGUF 7.64 GB + `qwen3vl_8b_w4a8` 6.31 GB + VAE bf16 0.68 GB), CFG 1, euler, ManualSigmas 8-step Turbo schedule | ComfyUI 0.50.0 (`mixa3607/comfyui-sm120`, sm_120, SageAttention 2, RTX 5070 Ti eGPU over CDI UUID, `--device nvidia.com/gpu=GPU-0977adcf…`) | 1024×1024 / 8 | 23.2 s first run (model load included); 7.1–11.1 s warm new prompt/seed | 14,096 MiB peak / 16,303 MiB; 12,720 MiB resident after | 2026-12-31 — via ComfyUI-OpenAI-Adapter (`/v1/images/generations`, model `qwen-image-2.1-turbo`), 100% GPU util during sampling; identical prompt+seed returns the ComfyUI cache in 1.0 s; host RAM: RSS flat 3.9 GiB during sampling (cgroup anon 2.5 GiB, page cache ~5 GiB), no weight offload needed (async offload + 9830 MiB pinned staging enabled; VmHWM 10.4 GiB from load) |
| same | same, internal RTX 5070 Laptop 8 GB (`--device nvidia.com/gpu=GPU-aab6496d…`, temporary test container; eGPU container stopped) | 1024×1024 / 8 | 40.5 s | 7,572 MiB peak / 7,768 MiB; host RAM RSS 10.96 GiB peak (anon 3.6→5.4 GiB) | 2026-12-31 — works unchanged via async weight offload to RAM, ~4–5× slower than eGPU; peak anon 5.4 GiB and file cache 0.5 GiB |
| same | same | 1536×1024 / 8 | 11.1 s warm | — | 2026-12-31 |

## Desktop

| Model / config | Engine | Context | Prefill | Time | Deep decode | Shallow decode | MTP acc | Date / notes |
|---|---|---:|---:|---:|---:|---:|---:|---|
| `qwen4-35b-a3b` (UD-IQ4_XS, 524288 window) | strata (CUDA, via LiteLLM :4000) | 4K (4,105) | 3848.7 t/s | 1.1 s | 196.4 | 172.9 | —/77% | 2026-12-05 — ctx-sweep, 256 gen tokens, cache_n=0; 4K recheck 3915 t/s / 192.8 deep |
| `qwen4-35b-a3b` (UD-IQ4_XS, 524288 window) | strata (CUDA, via LiteLLM :4000) | 8K (8,201) | 4234.5 t/s | 1.9 s | 169.2 | 196.2 | —/66% | 2026-12-05 — ctx-sweep, 256 gen tokens, cache_n=0 |
| `qwen4-35b-a3b` (UD-IQ4_XS, 524288 window) | strata (CUDA, via LiteLLM :4000) | 16K (16,156) | 4400.0 t/s | 3.7 s | 173.4 | 176.2 | —/67% | 2026-12-05 — ctx-sweep peak prefill |
| `qwen4-35b-a3b` (UD-IQ4_XS, 524288 window) | strata (CUDA, via LiteLLM :4000) | 32K (32,260) | 4349.8 t/s | 7.4 s | 173.8 | 168.0 | —/77% | 2026-12-05 — ctx-sweep, 256 gen tokens, cache_n=0 |
| `qwen4-35b-a3b` (UD-IQ4_XS, 524288 window) | strata (CUDA, via LiteLLM :4000) | 64K (65,299) | 4249.9 t/s | 15.4 s | 167.2 | 179.9 | —/66% | 2026-12-05 — ctx-sweep, 256 gen tokens, cache_n=0 |
| `qwen4-35b-a3b` (UD-IQ4_XS, 524288 window) | strata (CUDA, via LiteLLM :4000) | 128K (131,400) | 3983.8 t/s | 33.0 s | 162.2 | 184.7 | —/74% | 2026-12-05 — ctx-sweep, 256 gen tokens, cache_n=0 |
| `qwen4-35b-a3b` (UD-IQ4_XS, 524288 window) | strata (CUDA, via LiteLLM :4000) | 256K (263,549) | 3499.3 t/s | 75.3 s | 159.8 | 199.1 | —/76% | 2026-12-05 — ctx-sweep, 256 gen tokens, cache_n=0 |
| `qwen4-35b-a3b` (UD-IQ4_XS, 524288 window) | strata (CUDA, via LiteLLM :4000) | 500K (499,761) | 2885.3 t/s | 173.2 s | 150.0 | 190.8 | —/62% | 2026-12-05 — gateway's advertised 491520 cap did not reject it; one 511K trial discarded |
| `qwen3.8-flash-next` (Swift 1.5 IQ2_XS, direct :8080, r3) | strata (CUDA) | ~6.5K | 2036 t/s | — | 113.5 | 111.7 | 53%/71% | 2026-10-18 — tools/quality 4/4; longctx 49,998 tok @2392 t/s in 20.9 s; arena 33.0 GiB |
| `qwen3.8-flash-next` (via LiteLLM :4000, r2) | strata (CUDA) | ~6.5K | 2039 t/s | — | 111.8 | 110.2 | 51%/68% | 2026-10-18 — gateway cost within round noise |
| `qwen3.8-flash-next` (after context raised to 262144) | strata (CUDA) | ~8.6K (262K window) | 2041 t/s | — | 107.4 | 109.9 | 52%/65% | 2026-10-19 — tools/quality 4/4; arena unchanged at 33812 MiB |
| `qwen3.8-flash-next` (longctx needle) | strata (CUDA) | 120,895 | — | ~45 s | 119.7-147.7 | — | — | 2026-10-19 — needle found; 83.8% expert-cache hit |
| `qwen3.8-flash-next` (longctx needle) | strata (CUDA) | 197,451 | ~3230 t/s (engine) | 61 s | 132.1-156.3 | — | — | 2026-10-19 — needle found; 95.5% expert-cache hit; harness timings under-report Strata prompt counts |
| `qwen3.8-flash-next` (upstream 0.2.21, direct :8080, r3) | strata (HIP) | ~6.5K | 1864 t/s | — | 99.0 | 90.6 | 61%/67% | 2026-11-24 — tools/quality 4/4; longctx 197,451 tok @2235 t/s in 88.3 s; real-image vision, approval PASS |
| `qwen3.8-flash-next` (upstream 0.2.21, via gateway, r3) | strata (HIP) | ~6.5K | 1874 t/s | — | 99.2 | 89.2 | 56%/69% | 2026-11-24 — longctx 197,451 tok @2227 t/s in 88.7 s |
