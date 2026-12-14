# Local LLM stack — manual bring-up

Self-hosted, OpenAI-compatible inference on two machines. Agents talk to LiteLLM on
`:4000`; the engine behind each model name depends on the machine. For rules, engine
choices and measurement interpretation read `AGENTS.md`; for numbers read
`MEASUREMENTS.md`.

## 1. Paths and secrets

```bash
export LLAMA_MODELS_DIR=/var/mnt/data/llama/models
export STRATA_DATA_DIR=/var/mnt/data/llama/strata
export STRATA_WORK_DATA_DIR=/var/mnt/data/llama/strata-hip
```

`ai/litellm.env` (mode 0600, gitignored) holds `LITELLM_MASTER_KEY`, `STRATA_API_KEY`,
`OPENCODE_GO_API_KEY` and `DATABASE_URL` with the real Postgres password. Compose reads it
via `env_file` — do not interpolate those secrets from `${...:-default}` in `compose.yml`.

## 2. Weights (download manually into `$LLAMA_MODELS_DIR`)

| engine | files |
|---|---|
| `strata_nvda` (desktop) | `qwen4-35b-a3b-gsq-rco-iq3_s/` — Swift Qwen4 IQ3_S shard 1 + shard 2 (BF16 n-gram table) + `mmproj-Qwen4-35B-A3B-BF16.gguf`, published names |
| `strata_laptop` (laptop) | same folder and three files as desktop (`qwen4-35b-a3b-gsq-rco-iq3_s/`), staged on the laptop's own drive |
| `strata_hip` (desktop AMD) | Swift 1.5 `IQ3_S` shards with original filenames, plus `mmproj-Swift-Qwen3.8-Flash-Next-BF16.gguf` |
| `llama_swap_nvidia` (laptop, on demand) | `gemma-4-26B-A4B-it-qat-UD-Q4_K_XL.gguf`, its `mmproj-F16.gguf` and MTP head; `gemma-4-E4B-it-qat-UD-Q4_K_XL.gguf`, its mmproj and MTP head |
| `llama_swap_intel` (laptop, Arc) | `gemma-4-E2B-it-Q4_K_M.gguf` + mmproj, `LFM3-Omni-2B-Q8_0.gguf` + mmproj, `embeddinggemma-2-Q8_0.gguf` |
| `whisper_cpp` (both) | `whisper/ggml-large-v3-turbo.bin` |

Example for Swift (the exact include pattern follows the quant in `compose.yml`):

```bash
hf download ukisai/Swift-1.5-Qwen3.8-Flash-Next-GSQ-RCO-GGUF \
  --include "*IQ3_S*.gguf" \
  --include "mmproj-Swift-Qwen3.8-Flash-Next-BF16.gguf" \
  --local-dir "$LLAMA_MODELS_DIR"
```

Both NVIDIA services use the same Swift Qwen4 GSQ-RCO IQ3_S build. Download from ukisai's repo,
verify, then rename the two shards in place to Control's canonical ISTA names — the launcher's
stricter check looks for `Qwen4-35B-A3B-GSQ-RCO-IQ3_S-0000N-of-00002.gguf`, and staging the
published `Swift-...` names makes setup fail with "shard is missing". Renames are direct files,
never symlinks or hardlinks; keep both shards from the same build. Shard 2 is the BF16 n-gram
table (the bytes the build was quantized against), not Q8_0. Run this on each machine with that
machine's `$LLAMA_MODELS_DIR`:

```bash
D="$LLAMA_MODELS_DIR/qwen4-35b-a3b-gsq-rco-iq3_s"
hf download ukisai/Swift-Qwen4-35B-A3B-GSQ-RCO-GGUF \
  Swift-Qwen4-35B-A3B-GSQ-RCO-IQ3_S-00001-of-00002.gguf \
  Swift-Qwen4-35B-A3B-GSQ-RCO-IQ3_S-00002-of-00002.gguf \
  mmproj-Qwen4-35B-A3B-BF16.gguf --local-dir "$D"
(cd "$D" && sha256sum -c <(curl -sL https://huggingface.co/ukisai/Swift-Qwen4-35B-A3B-GSQ-RCO-GGUF/raw/main/SHA256SUMS | grep 'IQ3_S\|mmproj-Qwen4-35B-A3B-BF16'))
for n in 00001 00002; do
  mv "$D/Swift-Qwen4-35B-A3B-GSQ-RCO-IQ3_S-$n-of-00002.gguf" \
     "$D/Qwen4-35B-A3B-GSQ-RCO-IQ3_S-$n-of-00002.gguf"
done
```

`HF_HUB_DISABLE_XET=1` if the Xet channel stalls on the large shards. The drafter is the
build's own `blk.40` (no download); Strata writes `<shard>.done` markers into `/data`, so model
and data directories are mounted writable with the `:z` SELinux label. Whisper's model is
fetched with `download-ggml-model.sh large-v3-turbo` into `$LLAMA_MODELS_DIR/whisper`.

## 3. Bring up

```bash
cd ~/Projects/dockerfiles
git pull --ff-only
git submodule update --init --checkout ai/Strata

# laptop: Arc llama-swap + LiteLLM + qwen4 Strata (strata_laptop, 524288 ctx)
podman-compose -f ai/compose.yml -f ai/compose.litellm-laptop.yml --profile laptop --profile strata_laptop up -d --build

# desktop: build NVIDIA Strata once, then start both engines and the gateway
podman-compose -f ai/compose.yml -f ai/compose.litellm-desktop.yml --profile strata build strata_nvda
podman-compose -f ai/compose.yml -f ai/compose.litellm-desktop.yml --profile strata --profile server_work up -d
```

The LiteLLM service is defined once in `compose.yml`; its host-specific container name,
port bind, config mount and profiles come from the `compose.litellm-laptop.yml` or
`compose.litellm-desktop.yml` overlay. Both `-f` files are required on every invocation.

The AMD engine image is pulled as declared in `compose.yml` (currently
`ghcr.io/niko1221/strata:latest-rocm-gfx110x`). The laptop runs a dedicated `strata_laptop`
service — same image as the desktop's `strata_nvda`, Swift Qwen4 GSQ-RCO IQ3_S weights, same
`CONTEXT=524288`. `qwen4-35b-a3b-laptop` resolves to `strata_laptop:8080`.
On port 8081 the laptop runs either `strata_laptop` (`--profile strata_laptop`) or
`llama_swap_nvidia` (`--profile nvidia_llama_cpp`), never both.

## 4. Verify

```bash
curl -s localhost:4000/health/liveliness                 # wait 30-60 s after up
curl -s localhost:4000/v1/models -H "Authorization: Bearer $LITELLM_MASTER_KEY"
curl -s localhost:8081/health && curl -s localhost:8080/health
curl -s localhost:8080/metrics | jq '.engine | {arena_mib, expert_cache_mib, vram_free_mib}'
podman logs --tail 50 strata_laptop    # laptop; strata_nvda on desktop
podman logs --tail 50 strata_hip
curl -s localhost:8083/v1/audio/health                   # whisper.cpp, not /health

curl -s localhost:4000/v1/chat/completions \
  -H "Authorization: Bearer $LITELLM_MASTER_KEY" -H 'Content-Type: application/json' \
  -d '{"model":"qwen4-35b-a3b","messages":[{"role":"user","content":"hi"}],"max_tokens":64}'
```

HIP first boot must name `gfx1100` and a hipBLASLt tuning table in `podman logs strata_hip`,
and `/v1/status` must show `vram_reserve_mib: 4096`. A `403 Host ... not allowed` means
`STRATA_ALLOWED_HOSTS` lost the caller. Use `127.0.0.1`, not `localhost`, if connections
reset through IPv6. A bind-mounted config edit needs `podman restart <container>`.

## 5. Endpoints and names

| endpoint | use |
|---|---|
| `localhost:4000/v1` | LiteLLM gateway — point agents here |
| `localhost:4000/ui` | admin UI (`LITELLM_MASTER_KEY`) |
| `localhost:8081` | NVIDIA Strata — `strata_nvda` on desktop, `strata_laptop` on laptop; mutually exclusive with llama-swap dGPU |
| `localhost:8082` | laptop Arc llama-swap — embeddings resident, small models on request |
| `localhost:8083` | whisper.cpp STT — Hermes calls directly, not through LiteLLM |
| `localhost:8080` | desktop Strata `strata_hip` (AMD Swift), API key required; container-internal :8080 on both Strata services |

Gateway names: `qwen4-35b-a3b` (desktop NVIDIA Strata), `qwen4-35b-a3b-laptop` (laptop's
`strata_laptop`, 524288 ctx), `qwen3.8-flash-next` (Swift on desktop HIP), `hy4-flash` / `deepseek-v4.1-flash`
(OpenCode Go), `embeddinggemma-2` with `gemini-embedding-2` fallback. Both NVIDIA services serve
the id `qwen4-35b-a3b-gsq-rco-iq3_s`; the gateway aliases stay unchanged. Fallback chains are in
`litellm-config.{laptop,desktop}.yaml`.

Benchmark harness: `git clone git@github.com:amidg/llm-benchmarking.git`, then
`./smoke.py` after config changes and `./llmbench.py --tests all` before promoting a config.

## History

One-sentence changes, newest context first; full rationale was removed from this file.

- Both NVIDIA Strata services bumped from 0.2.28-cuda13 to the newest image tag 0.2.29-cuda13;
  HIP follows `latest-rocm-gfx110x` (already 0.2.29). Feed components remain Control/engine 0.1.79.
- Both NVIDIA services gained a 32768 MiB SSD conversation spill persisted across restarts;
  corrected the IQ3_S staging recipe to rename Swift shards to Control's canonical names.
- Both NVIDIA services switched from UD-IQ4_XS / ISTA IQ3_XXS to Swift Qwen4 GSQ-RCO IQ3_S
  (ukisai repo, ISTA's IQ3_S allocation); served id `qwen4-35b-a3b-gsq-rco-iq3_s` on both;
  benchmark pending.
- Laptop Qwen4 switched from UD-IQ4_XS to ISTA GSQ-RCO IQ3_XXS on Strata 0.2.28 (Control
  0.1.76, engine q4-lite 0.1.76, in-file MTP draft) and the laptop window rose to 524288 to
  match desktop; benchmark pending, UD-IQ4_XS stays on desktop.
- The laptop runs a dedicated `strata_laptop` service at 262144 context to reclaim host RAM.
- Desktop replaced llama.cpp with Strata because 125B-A6B weights never fit 16 GB VRAM.
- Swift 1.5 weights replaced base Qwen3.8 for shorter thinking traces.
- `qwen3.8-flash-next` is a deliberate alias for Swift; do not rename it.
- Qwen4-35B-A3B UD-IQ4_XS was added on the desktop 5070 Ti.
- The 7900 XTX now serves Swift through Strata HIP.
- The RDNA3 fork was abandoned; upstream HIP images are used.
- The arena pin is capped at 48 GiB; the display GPU keeps 4096 MiB reserved.
- NVFP4 was rejected: excessive RAM and slower decode than IQ2_XS.
- Desktop context is 524288; the gateway advertises 491520 input tokens.
- KV is int8 on NVIDIA Qwen4 and k8v4 on AMD Swift.
- Vision runs on CPU to protect VRAM for expert caches.
- Qwen4 4K-500K sweeps were measured through both gateways in December 2026.
- `laptop_strata` was deprecated; the laptop runs `strata_laptop` instead.
- Laptop strata-poly was removed; Tiel and Qwen3.6-35B were retired.
- RTX 5070 llama-swap models became on-demand; the Arc handles small models.
- Gemma-4-E4B QAT uses f16 KV for precision, not speed.
- MTP was promoted on dGPU and Strata, rejected on the Arc iGPU.
- whisper.cpp replaced the whisper-pro-asr stack; STT bypasses LiteLLM.
- Embeddings fall back from embeddinggemma-2 to Gemini Embedding 2.
- Small auxiliary roles moved to OpenCode Go models.
- The server_work conversation-cache spill settings remain an unmeasured candidate.
- Measurements moved into MEASUREMENTS.md; AGENTS.md became a durable operating guide.
- Prompt-cache poisoning and Strata timing under-reporting forced new sweep rules.
- A single-model sweep now salts prompts and validates prompt_n and cache_n.
- Old llama.cpp quant, thread and ubatch arms were kept in Legacy.
