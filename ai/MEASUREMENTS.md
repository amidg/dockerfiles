# MEASUREMENTS

Source of truth for throughput numbers on these two machines. `AGENTS.md` keeps the rules,
rationale and rejected options; this file keeps the numbers. Harness:
[amidg/llm-benchmarking](https://github.com/amidg/llm-benchmarking). The qwen4 context sweep
raw data is `llm-benchmarking/ctx-sweep-20261205/gateway.json`.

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

Basalt STQ 3.000bpw on the eGPU (2026-12-22, v0.10.0 release archive in `docker.io/local/basalt:0.10.0-cuda13`, compose service `basalt_nvda` with a scratch config override): loaded `cuda1=13.6 GiB` VRAM + `ram=11.9 GiB`; container RSS 18.96 GB after the full suite (within the 20 GB host-RAM cap), 98.1–99.7% decode expert-cache hit. Full `llmbench.py --tests all --rounds 3`: tools 4/4, quality 4/4, thinking on, approval PASS, longctx needle found at 49,980 tokens (`8054.1 t/s`, 6.2 s), vision PASS (`Red`); perf r1 7981.8 t/s prefill / 205.2 decode / 166.6 deep, r2–r3 hit prompt cache (35.8 / 6.2 t/s prefill), so quote the salted ctx_sweep. Against the same-GPU Strata GSQ-RCO-IQ3_S rows (2026-12-21), prefill is ~1.7–2.9× faster while deep decode collapses past 16K (4K/8K 228.7/238.6 vs 234.2/214.0; 32K 46.3 vs 221.5; 262K 48.3 vs 188.2; 500K 48.0 vs 171.1). This is not an apples-to-apples quant comparison: STQ 3.0bpw is a different quant and Basalt uses DFlash 2 drafting instead of Strata's MTP. The converted GSQ-RCO Basalt pack failed to load (`native dense: incompatible matrix blk.11.attn_k.weight`) and was deleted. Raw `llm-benchmarking/llmbench-20261222-basalt-stq3-egpu/results.json`.

Internal RTX 5070 link-monitor correction (2026-12-21): `nvidia-smi` sampled once per second during the 0.2.29 repeat sweep showed 1051/1125 samples at Gen 5, 1017 samples with GPU utilization >10% at Gen 5 x8; the remaining 73 samples were idle Gen 1 x8. The 0.2.37 sweep showed 772/817 samples at Gen 5 and 741 active samples at Gen 5 x8. The idle `Gen 1 x8` reading from a cold `nvidia-smi` snapshot is not the operating link and should not be used as the bottleneck hypothesis. The internal card has no x16 slot here; it is x8.

Internal Strata 0.2.27 rollback attempt (2026-12-21): `ghcr.io/niko1221/strata:0.2.27-cuda13` cannot launch the current IQ3_S pack. Container logs: `Qwen Qwen4-35B-A3B has no size GSQ-RCO-IQ3_S. It offers: Compact, Balanced, Ultra, UD-Q4_K_XL, UD-IQ4_XS, UD-IQ3_XXS.` Strata 0.2.28 also lacks GSQ-RCO app support; GSQ-RCO builds were added to the app in 0.2.29. The service was restored to the repo image `0.2.29-cuda13` after this test.

Interpretation:
- Strata `0.2.37-cuda13` / q4-lite `0.1.89` is the current best NVIDIA candidate for this 8 GB internal card.
- It is ~40% faster in prefill at every context, ~9–23% faster in deep decode at 32–64K, slower at 8/16K and 128–256K, and roughly equal at 500K.
- It runs with `pcie_frac=1.00`, 99.5–100% expert-cache hit, and 27–58% PCIe share. This is a more aggressive streaming mode than the 0.1.79 arm's `pcie_frac=0.25` and 88.5–90.8% hit.
- The repo default remains pinned to `0.2.29-cuda13`.

tandem.cpp on the internal RTX 5070 (2026-12-22, commit `b22c7816`, native K8V4 vector kernel compiled by adding `q8_0-q4_0` to `GGML_CUDA_FA_QUANTS` in a temporary build file, now removed from this repo):
- Config search on 8 GB VRAM:
  - `-c 524288 -ctk q8_0 -ctv q8_0`: fails KV allocation (`cudaMalloc 5440 MiB`).
  - `-c 524288 -ctk q4_0 -ctv q4_0`: fails compute buffers (`7872 MiB`).
  - K8V4, `-c 524288 -ngl 30 -b 1024 -ub 512 --moe-cache-mib 256`: loads, first request fails `cublasCreate_v2` resource allocation.
  - K8V4, `-c 524288 -ngl 4 -b 1024 -ub 256 -cmoe --moe-cache-mib 0`: loads and runs. 4K probe 194.3 t/s prefill / 10.9 deep; a 500K prompt at that rate would take ~43 min, so 500K is technically supported but not usable.
  - K8V4, `-c 262144 -ngl 24 -b 512 -ub 256 -cmoe --moe-cache-mib 0`: 4K probe 271.7 t/s prefill / 15.4 deep.
  - K8V4, `-c 270336 -ngl 16 -b 1024 -ub 512 -cmoe --moe-cache-mib 512 --moe-cache-margin-mib 1024 -t 6`: best usable 262K config above; idle ~3.84 GB container RSS, 7082 MiB VRAM, 405–414 t/s prefill, 10.4–16.6 deep.
  - `LLAMA_MOE_ARENA_MIB=4096` and `LLAMA_MOE_CPU=0` did not improve throughput.
- Full `llmbench.py --tests all --rounds 3` on the 270336 K8V4 config with `-mm mmproj-Qwen4-35B-A3B-BF16.gguf --no-mmproj-offload`: prefill 423 t/s, decode 16.2, deep 16.1, MTP acceptance 50%/60%, tools 4/4, quality 4/4, thinking on, approval PASS, longctx needle found at 49,980 tokens (`410.7 t/s`, 121.7 s), vision PASS (`red`). Idle container RSS 4.14 GB, 6924 MiB VRAM; raw `llm-benchmarking/llmbench-20261222-tandem-internal-vision/results.json`. Without the projector, vision fails (`image input is not supported`), so `-mm` plus `--no-mmproj-offload` is required.
- Full `llmbench.py --tests all --rounds 3` on the Strata same-session control: tools 4/4, quality 4/4, thinking on, approval PASS, longctx needle found at 49,980 tokens (`1933.6 t/s`, 25.8 s), vision PASS (`Red`), perf r1 1801.4 t/s prefill / 60.2 decode / 61.7 deep. Rounds 2–3 hit the prompt cache (26–31 t/s prefill), so quote the salted ctx-sweep and longctx numbers; raw `llm-benchmarking/llmbench-20261222-strata-control/results.json`.
- Same-session tandem vs Strata control (2026-12-22, 4K–256K): tandem prefill −76.6% to −78.6%, deep decode −59.6% to −78.0%, shallow decode −72.6% to −76.0%. At 256K tandem is 387.5 / 8.2 t/s versus Strata 1653.5 / 37.3 t/s.
- Recommendation: keep `strata_laptop`. Both engines pass the full capability suite with the projector attached, but tandem.cpp is ~4.3–4.7x slower in prefill and ~2.5–4.5x slower in deep decode at 262K because K8V4 plus 8 GB VRAM forces `-ngl 16` and a 512 MiB expert cache. Strata streams experts over PCIe with a 12.2 GiB pinned arena and still delivers 1653.5 / 37.3 t/s at 256K and 1357–1959 / 37.1–37.8 at 500K. tandem.cpp can load 262K and 500K with K8V4, but neither is competitive as the laptop's primary serving engine.

Laptop eGPU-arm state: `GPU=1`, GSQ-RCO-IQ3_S, `kv=int8`, `kv_resident=32768`,
`arena_mib=12512`, `expert_cache_mib=9908`, 15322/16303 MiB VRAM, 670 MiB engine VRAM free,
GPU link Gen 4 x4, host RAM 50 GiB used / 11 GiB available and 5.6 GiB swap after the 500K
row. The 2026-12-05 rows above are a different quant, `UD-IQ4_XS`; they are a reference, not
the GPU-only control.

Laptop internal-arm state: `GPU=0`, same GSQ-RCO-IQ3_S weights and context settings,
`arena_mib=12512`, `expert_cache_mib=2209`, `expert_slots=1809`, 7187/8151 MiB VRAM,
671 MiB engine VRAM free, GPU link Gen 1 x8. Host RAM after the 500K row: 53 GiB used,
8.7 GiB available, 9.1 GiB zram swap used; container RSS 39.38 GiB. This is the clean
same-quant GPU A/B for the eGPU rows above.

Laptop RAM at the current 524288 context (local engine `/metrics`, idle after the sweep):
**58.0 / 66.8 GB host RAM used**, 7.96 / 8.55 GB VRAM used (669 MiB free), arena 16640 MiB,
expert cache 1665 MiB, conversation cache 4.19 GB parked, `kv=int8`, `kv_resident=16384`.
The GGUF reports 41 blocks with a full-attention interval of 4 (≈11 KV-bearing layers),
2 KV heads × 256-byte key + 256-byte value → **≈11 KiB/token** of int8 KV outside the
resident window: ≈5.9 GB at 524K, ≈2.9 GB at 262K, ≈1.5 GB at 131K. These are estimates
from metadata, not a re-measurement at a smaller window. **No config was changed.**

Laptop RAM breakdown on the eGPU arm (2026-12-21, `strata_laptop` on the Thunderbolt-attached
RTX 5070 Ti via `GPU=1`, GSQ-RCO IQ3_S, 524288 ctx, `kv=int8`, idle right after load). The
container cgroup holds **27.3 GiB**; the `strata` engine process alone is **24.8 GiB RSS**
(measured from `/proc/<pid>/smaps`, cross-checked against engine `/metrics`). Where the
engine process's 24.8 GiB comes from:

- **12.22 GiB — pinned expert arena.** One `[anon]` mapping of exactly that size, matching
  `/metrics` `arena_mib: 12512` and the engine log `experts loaded: 12.22 GiB at 6.42 GiB/s`.
  This is the Qwen4 IQ3_S expert set kept in host RAM and partly locked for the GPU
  (`ulimits.memlock: -1`); it is the floor of the config, not tunable down.
- **6.62 GiB — shared `/dev/zero` regions.** 11 × 512 MiB (5.67 GiB) plus one 0.95 GiB
  region. The 11 × 512 MiB footprint tracks the RAM conversation-swap cache pool
  (`/metrics` `conversation_cache_mib: 5888`, 4 slots), budgeted at idle with
  `parked: 0, bytes: 0` — the slots are reserved, not filled. The 0.95 GiB region is pinned
  PCIe staging.
- **3.45 GiB — engine private scratch.** 2.01 GiB `[heap]` plus a 1.44 GiB `[anon]`
  mapping: tokenizer, server runtime, MTP and KV staging.
- **~0.3 GiB — mapped libraries.** `strata`, `libcublasLt`, `libcudart`, `libcuda`,
  `/dev/nvidiactl`.

Outside the engine process, in the same container: `strata-vision` 1.07 GiB RSS,
`serve.server` 0.19 GiB, `strata_control.runtime` 0.055 GiB. The cgroup's 27.3 GiB
additionally counts page-cache/shmem accounting: 17.7 GiB anon, 6.81 GiB shmem (the
`/dev/zero` regions), 9.53 GiB file (7.08 GiB mapped model pages), 0.11 GiB kernel.

Practical reading: the 12.2 GiB arena is fixed by the quant, and the 5.7 GiB RAM
conversation-swap pool is the discretionary part — setting `conversation-cache-mib=0`
frees that 5.7 GiB and turns every conversation switch into a full re-prefill. The
12 GiB `conversation-cache-mib=12288` slot lives in the desktop `strata_hip` service,
not in the laptop config, which has no explicit cache-size flag.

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

## Legacy

Old formats, retired models, tuning arms and abandoned configs. Kept so a rejected option
is not re-proposed without its measurement. Values are transcribed as recorded; where the
old table had no context field, `~6.5K` is the harness perf default.

History in one line each — the "why" behind the rows below:

- Desktop moved off llama.cpp to Strata: no quant of the 125B-A6B model fits 16 GB VRAM; Strata tiers hot experts in VRAM, the rest in pinned RAM, n-gram table on SSD.
- `qwen3.8-flash-next` deliberately names Swift 1.5 weights — fewer thinking tokens than base; do not rename it without the user.
- RDNA3 fork on the 7900 XTX bought +63% prefill but was abandoned 2026-11-24; upstream image is current.
- NVFP4 rejected: ~80 GB RAM needed and slower decode than IQ2_XS; arena pin never above 48 GiB, desktop HIP keeps a 4096 MiB VRAM reserve.
- Strata-poly on the laptop removed 2026-12-03; Tiel, Qwen3.6-35B, LFM2.5 retired; llama-swap on the 5070 is now on-demand.
- MTP is the biggest win on the dGPU and Strata, a loss on the Arc iGPU — it needs batching slack that a bandwidth-saturated device lacks.
- `deep` (generation after a long prompt) is the agent number; quoting shallow `decode` flattered configs that regress at depth.
- ubatch 2048 buys prefill; 1024 is what makes 128K fit. Six CPU threads beat 12-16. `--load-mode none` doubles prefill when experts are CPU-resident.
- KV `f16` on Arc was taken for precision, not speed (+4% deep inside noise); `q8_0` KV and `VISION=cpu` on Strata protect VRAM for the expert cache.
- Strata long-context `timings` under-report prompt size; quote the engine log, not the harness fields.
- Single-model prompt-cache hits produce `prompt_n=4` and fake prefill; sweep scripts must salt prompts and reject cached samples.
- The `server_work` conversation-cache spill settings are an unmeasured candidate (12288 MiB is an estimate, not a result).
- tandem.cpp K8V4 on the internal 5070 rejected 2026-12-22: 262K/500K load with CPU-heavy fallback but run 4–5x slower than Strata; native `q8_0-q4_0` kernel needed a custom build (removed).
- Converted GSQ-RCO-IQ3_S `.basalt` pack rejected 2026-12-22: `--gguf` conversion verified 1022/1022 tensors against the source GGUFs but lacks `dense_i8`, so Basalt v0.10.0 refuses to load it (`native dense: incompatible matrix blk.11.attn_k.weight`); pack deleted.

| Model / config | Engine | Context | Prefill | Time | Deep decode | Shallow decode | MTP acc | Date / notes |
|---|---|---:|---:|---:|---:|---:|---:|---|
| `qwen3.8-flash-next` (rdna3 fork incumbent, engine 0.1.55) | strata (HIP, rdna3 fork) | ~6.5K | 1086 t/s | — | 94.9 | — | 53%/81% | 2026-11-05/09 — same-session gate; tools/quality 4/4, longctx found @120K |
| `qwen3.8-flash-next` (fork Wave 0, image swap) | strata (HIP, rdna3 fork) | ~6.5K | 1144 t/s | — | 106.1 | — | 53%/69% | 2026-11-09 — prefill +5%, deep +12%; longctx 1348 t/s |
| `qwen3.8-flash-next` (fork Wave 1, prompt proj + fused-IQ) | strata (HIP, rdna3 fork) | ~6.5K | 1361 t/s | — | 107.7 | — | 54%/78% | 2026-11-09 — prefill +19%; longctx 1666 t/s; fork later abandoned |
| `qwen3.8-flash-next` (fork Wave 2, GDN) | strata (HIP, rdna3 fork) | ~6.5K | — | — | -5.1% vs incumbent | — | 51%/64% | 2026-11-09 — reverted; deep regression and acceptance -14 pts |
| `qwen3.8-flash-next` (fork Wave 3, pipeline/GR/rings) | strata (HIP, rdna3 fork) | ~6.5K | 1880 t/s | — | 107.8 | — | 54%/73% | 2026-11-09 — prefill +38%, deep flat; longctx 2158 t/s; abandoned 2026-11-24 |
| `qwen3.8-27b` (q5_0/q4_1, ub2048) | llama.cpp (7900 XTX) | ~6.5K | 743 t/s | — | 63.9 | 52.0 | 51%/82% | retired 2026-10-17 — tools/quality 4/4 |
| `qwen3.8-27b` (q5_0/q4_1, ub1024) | llama.cpp (7900 XTX) | ~6.5K | 731 t/s | — | 62.8 | 52.2 | 52%/80% | retired 2026-10-17 — tools/quality 4/4 |
| `qwen3.8-27b` (q4_0/q4_0, ub1024) | llama.cpp (7900 XTX) | ~6.5K | 735 t/s | — | 60.4 | 52.3 | 51%/73% | retired 2026-10-17 — tools/quality 4/4 |
| `qwen3.8-27b` (q4_0/q4_0, ub512) | llama.cpp (7900 XTX) | ~6.5K | 721 t/s | — | 61.4 | 51.0 | 48%/76% | retired 2026-10-17 — tools/quality 4/4 |
| `qwen3.6-35b` (as shipped, ncmoe 5, ub2048, presence penalty) | llama.cpp (7900 XTX) | ~6.5K | 2265 t/s | — | 53.0 | 43.4 | 57%/75% | retired 2026-10-17 |
| `qwen3.6-35b` (ncmoe 5, ub1024) | llama.cpp (7900 XTX) | ~6.5K | 1989 t/s | — | 54.1 | 44.2 | 53%/76% | retired 2026-10-17 |
| `qwen3.6-35b` (ncmoe 3, ub1024) | llama.cpp (7900 XTX) | ~6.5K | 2177 t/s | — | 66.7 | 59.6 | 59%/75% | retired 2026-10-17 |
| `qwen3.6-35b` (ncmoe 1, ub1024) | llama.cpp (7900 XTX) | ~6.5K | 2488 t/s | — | 89.4 | 82.1 | 53%/72% | retired 2026-10-17 |
| `qwen3.6-35b` (no ncmoe, ub1024) | llama.cpp (7900 XTX) | ~6.5K | 2094 t/s | — | 150.4 | 142.7 | 60%/73% | retired 2026-10-17 |
| `qwen3.6-35b` (promoted: no ncmoe, ub1024, temp 0.6) | llama.cpp (7900 XTX) | ~6.5K | 2115 t/s | — | 177.6 | 163.2 | 63%/80% | retired 2026-10-17 |
| `qwen3.8-27b` (effort none/low/medium/xhigh) | llama.cpp (7900 XTX) | ~6.5K | — | — | — | — | — | retired 2026-10-17 — reasoning chars 0/1535/1615/12226; completion tokens direct/860/1165/3551; 2 of 3 hit the 4096 cap at xhigh |
| `tiel-coder-35b` (strata-poly, 131K, UD-Q3_K_XL, vision on CPU) | strata-poly (laptop) | ~6.5K | 1704 t/s | — | 63.3-65.1 (51.2 r1 warm-up) | 59.7 | 60-81%/80-92% | 2026-10-19 — resident; 7544 MiB; 50K longctx 50,173 tok @1338 t/s in 37.5 s; tool/quality/approval all pass; removed 2026-12-03 |
| `tiel-coder-35b` (llama.cpp :8081 control) | llama.cpp (laptop RTX 5070) | ~6.5K | 1638 t/s | — | 32.6/34.5/33.5 | 26.7 | 44-52%/81% | 2026-10-19 — 50K longctx 49,968 tok @1451 t/s in 34.4 s |
| `tiel-coder-35b` (default agent, MTP, 131K, N=35, ub2048) | llama.cpp (llama-swap, RTX 5070) | ~6.5K | 1442 t/s | — | 40.1 | 31.7 | 47%/81% | 2026-10-18 — 7262 MiB at load, 7316 after image; 50K longctx 50,173 @1458 t/s in 34.4 s; 1-shot coding 30.8 s |
| `qwen3.6-35b` (Q3_K_XL, MTP, deleted 2026-10-19) | llama.cpp (llama-swap, RTX 5070) | ~6.5K | 1533 t/s | — | 39.9 | 33.3 | 56%/84% | 2026-10-18 — 7040 MiB at load, 7424 after image; 50K longctx 49,968 @1513 t/s in 33 s; 1-shot coding 61.6 s |
| `lfm2.5-24b` (retired, weights deleted) | llama.cpp (RTX 5070) | ~6.5K | 1804-2032 t/s | — | 33.9-37.3 | 39.6-41.3 | — | retired 2026-10-18 — ~7278 MiB |
| `tiel-coder-35b` (retired, weights deleted) | llama.cpp (RTX 5070) | ~6.5K | 897 t/s | — | 40.5 | 38.1 | 47%/55% | retired 2026-10-18 — 7402 MiB, RSS 18.6 GB |
| `qwen3.6-35b` (retired, MTP, 128K) | llama.cpp (RTX 5070) | 128K | 991 t/s | — | 46.3 (36.9 @118K) | 41.2 | — | retired 2026-10-17 — ~7275 MiB |
| no-MTP control (arm removed) | llama.cpp (RTX 5070) | ~6.5K | 410 t/s | — | 29.7 | 35.3 | — | historical — ~6100 MiB |
| `gemma-4-26b` (retired, MTP, vision, 128K) | llama.cpp (RTX 5070) | 128K | 1267 t/s | — | 26.3 | 25.3 | — | retired — ~7105 MiB |
| `lfm2.5-24b` (QAD Q4_0, N=24) | llama.cpp (RTX 5070) | ~6.5K | 1804 t/s | 26.5 s | 37.3 | 41.3 | — | retired 2026-10-18 — 45.9K longctx @1732 t/s; tools/quality 4/4 |
| `qwen3.6-35b` (MTP, N=35) | llama.cpp (RTX 5070) | ~6.5K | 883 t/s | 56.1 s | 34.6 | 30.8 | — | retired 2026-10-18 — 50.0K longctx @891 t/s; tools/quality 4/4 |
| `tiel-coder-35b` (MTP, N=35) | llama.cpp (RTX 5070) | ~6.5K | 894 t/s | — | 37.5 | 34.8 | 46%/55% | retired 2026-10-18 — 50.2K longctx @891 t/s; tools/quality 4/4 |
| `lfm2.5-24b` (no MTP, N=24) | llama.cpp (RTX 5070) | ~6.5K | 1918 t/s | — | 44.7 | 43.7 | — | retired 2026-10-18 — 45.9K longctx @1805 t/s; tools/quality 4/4 |
| `qwen3.6-35b` (MTP, N=35) | llama.cpp (RTX 5070) | ~6.5K | 939 t/s | — | 46.9 | 43.1 | 68%/78% | retired 2026-10-18 — 50.0K longctx @929 t/s; tools/quality 4/4 |
| `gemma-4-26b-a4b` (N=25) | llama.cpp (llama-swap, RTX 5070) | ~6.5K | — | — | — | — | — | 2026-10-18 — 7788 MiB at load; real 1280px image not tested, above budget |
| `gemma-4-26b-a4b` (N=26) | llama.cpp (llama-swap, RTX 5070) | ~6.5K | — | — | 35.7 | — | 62%/75% | 2026-10-18 — 7382 MiB, 769 free; real 1280px image crashed, HTTP 502 |
| `gemma-4-26b-a4b` (N=27, promoted) | llama.cpp (llama-swap, RTX 5070) | ~6.5K | — | — | 35.0 | — | 62%/75% | 2026-10-18 — 6974 MiB; real 1280px image passed, ends 7418 MiB |
| `gemma-4-26b-a4b` (n-max 1) | llama.cpp (RTX 5070) | ~6.5K | — | — | 32.2 | 32.9 | 73%/87% | 2026-10-18 — draft-depth tuning arm |
| `gemma-4-26b-a4b` (n-max 2, promoted) | llama.cpp (RTX 5070) | ~6.5K | — | — | 35.7 | 34.7 | 62%/75% | 2026-10-18 — tools/quality 4/4 |
| `gemma-4-26b-a4b` (n-max 3) | llama.cpp (RTX 5070) | ~6.5K | — | — | 37.3 | 31.6 | 52%/79% | 2026-10-18 — tools/quality 4/4; not promoted |
| `qwen3.6-35b` (projector on GPU, N=37) | llama.cpp (RTX 5070) | ~6.5K | 1197 t/s | — | 36.0 | — | 59%/78% | 2026-10-18 — 7784 MiB; 1280px image PASS with 519 MiB free |
| `qwen3.6-35b` (no projector, N=35) | llama.cpp (RTX 5070) | ~6.5K | 1210 t/s | — | 38.0 | — | 56%/79% | 2026-10-18 — 7040 MiB; image check rejected though clean |
| `qwen3.6-35b` (projector on CPU, promoted) | llama.cpp (RTX 5070) | ~6.5K | 1213 t/s | — | 39.8 | — | 65%/79% | 2026-10-18 — N=35, 7040 MiB, 1280px PASS with 1405 MiB free in ~40 s |
| `qwen3.6-35b` (N=34, mmproj, MTP) | llama.cpp (dGPU + CPU experts) | ~6.5K | 454 t/s | — | 31.4 | 37.2 | — | historical — 6947 MiB |
| `qwen3.6-35b` (N=33, mmproj, MTP) | llama.cpp (dGPU + CPU experts) | ~6.5K | 461 t/s | — | 31.8 | 37.3 | — | historical — ~7452 MiB |
| `qwen3.6-35b` (N=31, no mmproj) | llama.cpp (dGPU + CPU experts) | ~6.5K | 483 t/s | — | 31.7 | 38.8 | — | historical — ~6100 MiB; N is nearly free without MTP |
| `qwen3.6-35b` (N=34, MTP) | llama.cpp (dGPU + CPU experts) | ~6.5K | 1329 t/s | — | 47.6 | 43.3 | — | historical — MTP makes N expensive |
| `qwen3.6-35b` (N=38, MTP) | llama.cpp (dGPU + CPU experts) | ~6.5K | 1278 t/s | — | 44.3 | 39.3 | — | historical |
| `qwen3.6-35b` (64K, N=34, ub2048) | llama.cpp (dGPU + CPU experts) | 64K | 1322 t/s | — | 47.1 | — | 77% @depth | 2026-08-06 — 442 MiB free |
| `qwen3.6-35b` (96K, N=34, ub2048) | llama.cpp (dGPU + CPU experts) | 96K | — | — | — | — | — | 2026-08-06 — OOM |
| `qwen3.6-35b` (96K, N=35, ub2048) | llama.cpp (dGPU + CPU experts) | 96K | 1316 t/s | — | 46.0 | — | 77% | 2026-08-06 — 390 MiB free |
| `qwen3.6-35b` (96K, N=34, ub1024) | llama.cpp (dGPU + CPU experts) | 96K | 1004 t/s | — | 48.1 | — | 80% | 2026-08-06 — 408 MiB free |
| `qwen3.6-35b` (128K, N=34, ub1024) | llama.cpp (dGPU + CPU experts) | 128K | — | — | — | — | — | 2026-08-06 — OOM |
| `qwen3.6-35b` (128K, N=34, ub512) | llama.cpp (dGPU + CPU experts) | 128K | — | — | — | — | — | 2026-08-06 — 294 MiB free, surrenders 3x prefill |
| `qwen3.6-35b` (128K, N=35, ub1024, promoted) | llama.cpp (dGPU + CPU experts) | 128K | 989 t/s | — | 46.8 | — | 78% | 2026-08-06 — 468 MiB free |
| `qwen3.6-35b` (128K, N=36, ub1024) | llama.cpp (dGPU + CPU experts) | 128K | 975 t/s | — | 43.5 | — | 71% | 2026-08-06 — 932 MiB free |
| `qwen3.6-35b` (threads unset, 16 spawned) | llama.cpp (CPU experts) | ~6.5K | 448 t/s | — | 30.5 | 34.2 | — | historical |
| `qwen3.6-35b` (14 threads, strict 0-13) | llama.cpp (CPU experts) | ~6.5K | 455 t/s | — | 22.3 | 25.0 | — | historical |
| `qwen3.6-35b` (12 threads, strict 0-11) | llama.cpp (CPU experts) | ~6.5K | 453 t/s | — | 22.2 | 25.0 | — | historical |
| `qwen3.6-35b` (8 threads, strict 0-7) | llama.cpp (CPU experts) | ~6.5K | 453 t/s | — | 26.8 | 33.7 | — | historical |
| `qwen3.6-35b` (6 threads, strict 0-5, promoted) | llama.cpp (CPU experts) | ~6.5K | 453 t/s | — | 31.6 | 36.9 | — | historical — prefill unaffected, decode +~5% over 16 threads |
| `qwen3.6-35b` (ub512, dGPU MTP N=34) | llama.cpp (dGPU + CPU experts) | ~6.5K | 334-431 t/s | — | 44.9 | — | — | 2026-08-06 |
| `qwen3.6-35b` (ub2048, dGPU MTP N=34) | llama.cpp (dGPU + CPU experts) | ~6.5K | 1011-1324 t/s | — | 46.4-46.9 | — | — | 2026-08-06 — triples prefill; promoted where VRAM allows |
| `gemma-4-26b` (Q4_K_M, no MTP, N=26) | llama.cpp (RTX 5070) | ~6.5K | 1721 t/s | — | 22.8 | — | — | 2026-08-06 — 412 MiB free after 1280px image |
| `gemma-4-26b` (Q4_K_M + MTP, N=28) | llama.cpp (RTX 5070) | ~6.5K | 1660 t/s | — | 26.1 | — | 65%/75% | 2026-08-06 — 104 MiB free, too thin |
| `gemma-4-26b` (Q4_K_M + MTP, N=30, promoted) | llama.cpp (RTX 5070) | ~6.5K | 1621 t/s | — | 24.9 | — | 60%/75% | 2026-08-06 — 1172 MiB free after image |
| `qwen3.6-35b` (UD-Q4_K_M, CPU-offloaded) | llama.cpp (dGPU + CPU experts) | ~6.5K | 411 t/s | — | 31.4 | 36.6 | — | historical — 6985 MiB |
| `qwen3.6-35b` (UD-Q4_K_XL, CPU-offloaded) | llama.cpp (dGPU + CPU experts) | ~6.5K | 408 t/s | — | 30.4 | 35.6 | — | historical — 7103 MiB; smaller quant did not win |
| `qwen3.6-35b` (MTP-UD-Q4_K_M) | llama.cpp (RTX 5070) | ~6.5K | 1331 t/s | — | 47.6 | 42.0 | 60%/77% | 2026-08-06 — tools/quality 4/4 |
| `qwen3.6-35b` (MTP-UD-Q3_K_XL) | llama.cpp (RTX 5070) | ~6.5K | 1477 t/s | — | 43.3 | 37.8 | 58%/78% | 2026-08-06 — tools/quality 4/4 |
| `qwen3.6-35b` (CUDA dGPU + CPU experts) | llama.cpp (Vulkan diagnostic) | ~6.5K | 425 t/s | — | 29.3 | — | — | 2026-08 — CUDA baseline |
| `qwen3.6-35b` (Vulkan dGPU + CPU experts) | llama.cpp (Vulkan diagnostic) | ~6.5K | 224.8 t/s | — | 9.67 | — | — | 2026-08 — diagnostic only |
| `qwen3.6-35b` (Vulkan dGPU + Arc experts) | llama.cpp (Vulkan diagnostic) | ~6.5K | 135.5 t/s | — | 12.00 | — | — | 2026-08 — diagnostic only |
| `whisper.cpp large-v3-turbo` (ASR, -t 8) | whisper.cpp (CPU) | 60 s clip | — | 18.5-20.6 s | — | — | — | historical — not an LLM; transcript wall time |
| `qwen3.6-35b` (temp 1.0, presence penalty 1.5, as shipped) | llama.cpp (7900 XTX) | ~6.5K | — | — | 150.4 | — | 57%/73% | retired 2026-10-17 — sampler tuning |
| `qwen3.6-35b` (temp 1.0, presence penalty 0.0) | llama.cpp (7900 XTX) | ~6.5K | — | — | 177.7 | — | 61%/80% | retired 2026-10-17 |
| `qwen3.6-35b` (temp 0.7, presence penalty 0.0) | llama.cpp (7900 XTX) | ~6.5K | — | — | 177.6 | — | 63%/80% | retired 2026-10-17 |
| `qwen3.6-35b` (temp 0.6, presence penalty 0.0, promoted) | llama.cpp (7900 XTX) | ~6.5K | — | — | 177.6 | — | 63%/80% | retired 2026-10-17 |
| `gemma-4-26b-a4b` (n-max 2, p-min default, promoted) | llama.cpp (RTX 5070) | ~6.5K | — | — | 40.1 | — | 47%/81% | 2026-10-18 — quality 4/4 |
| `gemma-4-26b-a4b` (n-max 3) | llama.cpp (RTX 5070) | ~6.5K | — | — | 34.9 | — | 34%/59% | 2026-10-18 — quality 4/4, rejected |
| `gemma-4-26b-a4b` (n-max 2, spec-draft-p-min 0.8) | llama.cpp (RTX 5070) | ~6.5K | — | — | 28.8 | — | 87%/98% | 2026-10-18 — acceptance up, deep down; rejected |
| `qwen3.6-35b` (projector on CPU, N=35, promoted) | llama.cpp (RTX 5070) | ~6.5K | — | — | 39.8 | — | — | retired 2026-10-18 — 6746 MiB after image, 1405 MiB free |
| `qwen3.6-35b` (projector on CPU, N=34) | llama.cpp (RTX 5070) | ~6.5K | — | — | 38.7 | — | — | retired 2026-10-18 — 7152 MiB after image, 999 MiB free |
| `qwen3.6-35b` (projector on CPU, N=33) | llama.cpp (RTX 5070) | ~6.5K | — | — | 39.9 | — | — | retired 2026-10-18 — 7482 MiB after image, 669 MiB free |
| `tiel-coder-35b` (n-max 2 / Q3_K_S head, control) | llama.cpp (RTX 5070) | ~6.5K | — | — | — | — | 47-51%/55% | retired 2026-10-18 — tools/quality 4/4 |
| `tiel-coder-35b` (n-max 2 / Q8_0 head) | llama.cpp (RTX 5070) | ~6.5K | — | — | — | — | 45-51%/57% | retired 2026-10-18 — needs N=36; tools/quality 4/4 |
| `tiel-coder-35b` (n-max 3 / Q8_0 head) | llama.cpp (RTX 5070) | ~6.5K | — | — | — | — | 39%/53% | retired 2026-10-18 — worse; tools/quality 4/4 |
| `qwen3.6-35b` (mmap, default load mode) | llama.cpp (dGPU + CPU experts) | ~6.5K | 334 t/s | — | 44.9 | — | — | historical |
| `qwen3.6-35b` (`--load-mode none`) | llama.cpp (dGPU + CPU experts) | ~6.5K | 667 t/s | — | 48.6 | — | — | historical — doubles prefill, no cold-start penalty |
| `gemma-4-26b` (UD-Q4_K_M) | llama.cpp (RTX 5070) | ~6.5K | 1722 t/s | — | 22.8 | — | — | 2026-08-06 — tools 4/4, quality 4/4 |
| `gemma-4-26b` (UD-Q4_K_XL) | llama.cpp (RTX 5070) | ~6.5K | 1718 t/s | — | 22.8 | — | — | 2026-08-06 — tools 4/4, quality 3/4; rejected |
| `qwen3.6-35b` (MTP acceptance, shallow) | llama.cpp (dGPU + CPU experts) | ~0K | — | — | — | — | 56-65% | 2026-08-06 — acceptance by depth, stable across quants |
| `qwen3.6-35b` (MTP acceptance, deep) | llama.cpp (dGPU + CPU experts) | ~6.5K | — | — | — | — | 77-78% | 2026-08-06 |
| `qwen3.6-35b` (MTP + parallel 1, @6.5K) | llama.cpp (dGPU + CPU experts) | ~6.5K | — | — | 46.8-47.6 | — | 77-78% @depth | 2026-08 — 7275 MiB; children serialize at concurrency 1 |
| `qwen3.6-35b` (MTP + parallel 1, @58K) | llama.cpp (dGPU + CPU experts) | 58K | — | — | 40.4 | — | — | 2026-08 — deep penalty at agent context depth |
| `qwen3.6-35b` (no MTP + parallel 3, kv-unified, @6.5K) | llama.cpp (dGPU + CPU experts) | ~6.5K | — | — | 29.7-31.2 | — | — | 2026-08 — ~6100 MiB (~1.1 GB freed); 3-way concurrency unproven |
| `qwen3.6-35b` (no MTP + parallel 3, kv-unified, @58K) | llama.cpp (dGPU + CPU experts) | 58K | — | — | 15.6 | — | — | 2026-08 — rejected; loss worst exactly at agent depth |
| `gemma-4-e2b` (no MTP, ub2048) | llama.cpp (Arc iGPU) | ~6.5K | 704 t/s | — | 14.3 | 17.1 | — | 2026-08-06 — 2 rounds, one session |
| `gemma-4-e2b` (no MTP, ub1024) | llama.cpp (Arc iGPU) | ~6.5K | 672 t/s | — | 14.3 | 16.8 | — | 2026-08-06 |
| `gemma-4-e2b` (+MTP, ub2048) | llama.cpp (Arc iGPU) | ~6.5K | 726 t/s | — | 12.2 | 18.3 | 37%/41% | 2026-08-06 — MTP improves shallow, destroys deep |
| `gemma-4-e2b` (+MTP, ub1024) | llama.cpp (Arc iGPU) | ~6.5K | 695 t/s | — | 11.5 | 18.6 | 39%/29% | 2026-08-06 |
| `gemma-4-e4b` (no MTP, ub1024) | llama.cpp (Arc iGPU) | ~6.5K | 481 t/s | — | 10.1 | 11.3 | — | 2026-08-06 |
| `gemma-4-e4b` (+MTP, ub1024) | llama.cpp (Arc iGPU) | ~6.5K | 473 t/s | — | 9.8 | 13.4 | 39%/38% | 2026-08-06 |
| `gemma-4-e4b` (+MTP, ub2048) | llama.cpp (Arc iGPU) | ~6.5K | 504 t/s | — | 8.9 | 13.7 | 38%/38% | 2026-08-06 |
| `gemma-4-e2b` (ub1024, superseded ubatch sweep) | llama.cpp (Arc iGPU) | ~6.5K | 672 t/s | — | 14.3 | 16.8 | — | 2026-08-06 — 3 rounds, no MTP; old sweep superseded |
| `gemma-4-e2b` (ub2048, promoted) | llama.cpp (Arc iGPU) | ~6.5K | 704 t/s | — | 14.3 | 17.1 | — | 2026-08-06 — 3 rounds, no MTP |
| `gemma-4-e2b` (q8_0 KV) | llama.cpp (Arc iGPU) | 53K | 715 t/s | — | 14.4 | 17.0 | — | 2026-08-06 — 3 rounds; needle found at 464 t/s |
| `gemma-4-e2b` (f16 KV) | llama.cpp (Arc iGPU) | 53K | 727 t/s | — | 15.0 | 17.7 | — | 2026-08-06 — +4% deep inside noise; needle found at 463 t/s |
