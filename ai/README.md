# Local LLM stack — Strata (laptop + desktop) / llama-swap (manual) + LiteLLM

Self-hosted inference for the Hermes agent across two machines. One OpenAI-compatible
endpoint, stable model names, per-machine engine behind them.

This file is **how to run it**. For why anything is tuned the way it is — and the traps
that cost hours — read [`AGENTS.md`](AGENTS.md). Current and legacy throughput figures live
in [`MEASUREMENTS.md`](MEASUREMENTS.md).

> Current names (2026-12-04): desktop profile `strata` runs container `strata` (NVIDIA
> Qwen4, host :8081); `server_work` runs container `strata_hip` (:8080); the laptop
> service/container is `laptop_strata` (:8080). Older sections keep pre-rename names.

## Run it

```bash
export LLAMA_MODELS_DIR=/var/mnt/data/llama/models   # where the GGUFs live
export STRATA_DATA_DIR=/var/mnt/data/llama/strata    # same path on both machines: the engine's /data
# server_work keeps its own data dir: /var/mnt/data/llama/strata-hip (STRATA_WORK_DATA_DIR overrides)

# laptop: llama-swap on the RTX 5070 + Arc iGPU + LiteLLM (the dGPU tier is now part
# of the laptop profile; --profile nvidia_llama_cpp still starts it alone)
podman-compose -f ai/compose.yml --profile laptop up -d --build

# desktop — both engines at once: NVIDIA Qwen4 (5070 Ti) + AMD Swift (7900 XTX)
podman-compose -f ai/compose.yml --profile strata --profile server_work up -d
```

Building the desktop engines (first use and after a submodule bump; compiles from the pinned
submodule on the machine it runs on, minutes):

```bash
podman-compose -f ai/compose.yml --profile server_home build strata
```

`server_home` is the only profile that builds from source (CUDA, on the machine it runs on).
`server_work` pulls a published image, `ghcr.io/niko1221/strata:0.2.21-rocm-gfx110x`
(upstream, engine 0.1.67), which carries the HIP engine, the CPU and GPU picture readers,
and the gfx1100 hipBLASLt tuning tables. (The rdna3 fork is abandoned as of 2026-11-24;
its image stays in the local registry as rollback.) Update is just a pull and
`podman restart litellm_server` after the recreate. `VRAM_RESERVE_MIB=4096` still applies
via `STRATA_SET` and leaves 4GB for the desktop the card drives. LiteLLM needs ~30-60s. Poll before sending traffic:

```bash
curl -s localhost:4000/health/liveliness
```

| endpoint | what |
|---|---|
| `localhost:4000/v1` | LiteLLM gateway — **point agents here** |
| `localhost:4000/ui` | admin (log in with `LITELLM_MASTER_KEY`) |
| `localhost:8081` | laptop primary GPU (RTX 5070), direct to llama-swap — manual `--profile nvidia_llama_cpp` only |
| `localhost:8082` | laptop Arc iGPU (llama-swap) — `embeddinggemma-2` resident; `gemma-4-e2b` and `lfm3-omni-2b` on request |
| `localhost:8083` | whisper.cpp STT (`whisper_cpp`, CPU, in every profile; no diarization) |
| `localhost:8080` | Strata: desktop (5070 Ti in `server_home`, 7900 XTX in `server_work`) or laptop (RTX 5070, `laptop` profile) — API key required |

Secrets in `ai/litellm.env`, models in `$LLAMA_MODELS_DIR`.

**Removed from all default deployments:** Open WebUI, n8n, ollama and the research stack.
There is no Open WebUI compose service, volume or profile; `OPENAI_API_KEY` and
`SERVER_API_KEY` are gone from `ai/litellm.env`. `LITELLM_MASTER_KEY` is the single
gateway bearer token, and `STRATA_API_KEY` authenticates the local Strata services.
Historical cleanup commands in `strata_plan.md` and the 2026-10-18 report (both removed
2026-12-04, git history retains them) are records, not current deployment steps.

## Desktop: Strata + Swift 1.5 (Qwen3.8-Flash-Next)

The desktop runs **Strata** (`ai/Strata`, pinned to its release tag) instead of llama.cpp:
a 125B-A6B MoE that never fits in VRAM, run as a GPU expert cache (5070 Ti 16GB) +
page-locked expert arena in system RAM + the n-gram table on the SSD. The 7900 XTX is the
display card and is **not** used for inference — Strata cannot mix HIP and CUDA in one run,
and its container is CUDA-only.

The weights are **Swift 1.5** (`ukisai/Swift-1.5-Qwen3.8-Flash-Next-…`, Strata family
`swift`) — UkisAI's post-train of the same model, tuned for ~63% fewer thinking tokens and
1.8× sooner answers at stated <1% quality loss. Its IQ2_XS measures better than the base
model's IQ2_XS on 7/8 eval sets at the same arena size. License: Swift Open License 1.0
(not Apache-2.0).

| | |
|---|---|
| GPU | 5070 Ti 16GB (`--vram-reserve` default) |
| RAM | expert arena capped at `STRATA_ARENA_PIN_GIB=40` of 96GB — **40GB is the maximum**, 48GB only for the documented worst case below |
| SSD | `${STRATA_DATA_DIR:-/var/mnt/data/llama/strata}` → `/data:z` (n-gram table, MTP draft, pack, caches) — the mount carries the SELinux `:z` label or the container cannot write it |
| context | 262144 |
| KV | `k8v4` |
| vision | **cpu** — the engine only recommends the GPU encoder at ≥23.5GB VRAM (upstream #2406); on 16GB the CPU encoder frees ~1.1-1.4GB for the expert cache at a 3-5% decode cost |
| model name | `qwen3.8-flash-next` (LiteLLM → `http://strata:8080/v1`) — deliberately names the Swift weights |

**Measured 2026-10-18** (first real run; full write-up in
[`reports/strata-report-2026-10-18.md`](reports/strata-report-2026-10-18.md)):
**2036 t/s prefill, 113.5 t/s deep decode**, tools 4/4, quality 4/4, a 50K-token needle in
20.9 s, vision correct on real 1280px images (~3 s each) — roughly **3× the laptop's main
model on deep decode**, with LiteLLM adding no measurable cost. Arena 33.0 GiB of the
40 GiB pin; warm restart 20 s.

**Context raised to 262144 on 2026-10-19** (KV is only 13 × 816 B/token here, so the whole
window adds 2.6 GiB of pinned RAM and no VRAM): a **197 451-token prompt is fully read in
61 s** with the needle found and decode still 132-156 t/s at that depth; perf at ~8.6K is
unchanged (2041 t/s prefill, 107.4 t/s deep).

### Weights to download (manual, into `$LLAMA_MODELS_DIR`)

```bash
export LLAMA_MODELS_DIR=/var/mnt/data/llama/models
cd $LLAMA_MODELS_DIR
hf download ukisai/Swift-1.5-Qwen3.8-Flash-Next-GSQ-RCO-GGUF \
  --include "Swift-Qwen3.8-Flash-Next-GSQ-RCO-IQ2_XS-*.gguf" \
  --include "mmproj-Swift-Qwen3.8-Flash-Next-BF16.gguf" \
  --local-dir .
```

- Swift **IQ2_XS** GGUF shards, **original filenames** — Strata matches the first shard by
  the canonical `*-00001-of-*.gguf` name containing the model name; roughly 68GB
- `mmproj-Swift-Qwen3.8-Flash-Next-BF16.gguf` (~0.91GB) — **Swift ships its own projector**;
  the base model's `mmproj-Qwen3.8-Flash-Next-BF16.gguf` is not reused
- **Do not download**: the base ISTA shards (not needed, ~28GB wasted), Swift `Q2_0`
  (Strata's packer cannot handle its shard split — upstream #171), or any MTP file
  (Strata fetches the draft, ~6GB, into `/data` on first start)

Strata writes `<shard>.done` checksum markers next to the GGUFs, which is why the models
dir is mounted writable.

### Roll out on the desktop (manual)

```bash
cd ~/Projects/dockerfiles
git pull --ff-only
git submodule update --init --checkout ai/Strata

export LLAMA_MODELS_DIR=/var/mnt/data/llama/models
export STRATA_DATA_DIR=/var/mnt/data/llama/strata   # override the compose default
hf download ukisai/... # the two lines above
mkdir -p "$STRATA_DATA_DIR"

podman-compose -f ai/compose.yml --profile server_home build strata
podman-compose -f ai/compose.yml --profile server_home up -d
podman logs -f strata        # minutes of expected silence: pack unpack, draft fetch, arena load
```

On the 7900 XTX (`server_work`): the same model weights, a separate data dir, and the first
build is the HIP image (~10 GB of TheRock wheels inside it):

```bash
mkdir -p /var/mnt/data/llama/strata-hip
podman-compose -f ai/compose.yml --profile strata --profile server_work up -d
podman logs -f strata_hip       # AMD Swift first setup: image encoder, profile, arena
podman logs -f strata     # NVIDIA Qwen4 first setup (needs staged shards)
```

Check the HIP wiring on first boot: `podman logs strata_hip | grep -i 'hip\|hipBLASLt tuning table'`
— the engine must name gfx1100 and the setup pass reports the tuning table it found (no table
for the installed hipBLASLt simply means plain hipBLAS, with the reason in the log); then
`/v1/status` must show `vram_reserve_mib: 4096` and the desktop must stay usable under load.

### First-boot checklist

1. **Health** — `curl -s 127.0.0.1:8080/health`.
2. **GPU wiring** — the engine must report the card (`podman logs strata | head -50`,
   Strata's `/v1/status`): the 5070 Ti under `server_home`, the 7900 XTX plus
   `hipBLASLt tuning table: …` under `server_work`. `base_nvidia` works under podman:
   podman-compose turns the reservation into explicit device mounts *and* adds
   `security-opt label=disable` itself. Only if the log shows no GPU: `sudo nvidia-ctk cdi
   generate --output=/etc/cdi/nvidia.yaml` and swap the `extends: base_nvidia` block for
   `devices: ["nvidia.com/gpu=all"]`. The HIP service uses `base_amdgpu` (`/dev/kfd`, privileged).
3. **Arena** — `curl -s 127.0.0.1:8080/metrics | jq '.engine.arena_mib'` (IQ2_XS ≈ 33 GiB,
   under the 40 GiB `STRATA_ARENA_PIN_GIB` cap). **Not `VmLck`** — this build pins with
   `cudaHostRegister`, which leaves `/proc/<pid>/status` at `VmLck: 0`. Confirm the desktop
   stays responsive.
4. **Model id** — `curl -s 127.0.0.1:8080/v1/models` advertises Strata's own id
   (`swift-1.5-iq2_xs`), which is **not** the gateway name. Leave the LiteLLM `model_name`
   as `qwen3.8-flash-next`; Strata accepts the forwarded name. The gateway would only need
   a change if Strata rejected it (it would 404/400, not silently misroute).
5. **Gateway** — after ~30-60s, `curl -s localhost:4000/health/liveliness`, then a real
   completion with `model: qwen3.8-flash-next` through `:4000/v1`. A `403 Host 'strata:8080'
   is not allowed` here means `STRATA_ALLOWED_HOSTS` lost its `strata` entry.

### Quant ladder (only step down this path if IQ2_XS disappoints)

| step | env | arena | cost |
|---|---|---|---|
| **default** | `MODEL=IQ3_S FAMILY=swift STRATA_ARENA_PIN_GIB=48` | ~46.8 GiB | — |
| fallback | `MODEL=IQ3_XXS FAMILY=swift STRATA_ARENA_PIN_GIB=44` | ~42.9 GiB | KLD 0.240 (vs IQ3_S 0.145), ~15% faster decode |
| out of scope | Unsloth `UD-IQ4_XS` (65.4 GiB experts), `NVFP4` (68 GiB) | — | exceeds the 48 GiB worst case |

**Never raise the pin past 48GB**, and the base-model rollback is `FAMILY=qwen` plus the
base mmproj (same `MODEL=IQ2_XS`).

## Laptop: Strata on the RTX 5070 (default)

The laptop's default dGPU instance is now upstream Strata
(`ghcr.io/niko1221/strata:latest-cuda13`, container `strata`, port 8080) with
`FAMILY=inkling-2-mini`, `MODEL=GSQ-RCO-IQ3_S` and `MODEL_PATH=/models/inkling`.
It serves the ISTA GSQ-RCO IQ3_S GGUF already on the box. The Strata Vision shard
(`Inkling-2-Mini-Vision-v2.strata`) and DFlash 2 sidecar (`dflash2.safetensors`) are
staged beside it, so `VISION=cpu` and `DRAFTING=auto` are on.
The gateway name was `inkling-2-mini-iq3_s` → `http://strata:8080/v1` as
`inkling-2-mini-gsq-rco-iq3_s` until 2026-12-04, when that LiteLLM entry was removed;
call `:8080` directly for Inkling now.

`nvidia_llama_swap` with the `inkling-2-mini-iq3_s` llama.cpp entry is still
available under the manual `--profile nvidia_llama_cpp`; it is not part of the
default `laptop` profile because both engines want the same 8 GB card.
**PolyStrata was removed entirely 2026-12-03:** the `ai/PolyStrata` submodule and
`ai/polystrata.Dockerfile` are deleted (git history retains them) — the laptop runs
the published upstream image. No inference test has been run.

| | |
|---|---|
| GPU | RTX 5070 Laptop 8GB — published image `ghcr.io/niko1221/strata:latest-cuda13`, no local build |
| RAM | no arena pin; the engine pins memory, so `ulimits.memlock: -1` is mandatory |
| SSD | `${STRATA_DATA_DIR:-/var/mnt/data/llama/strata}` → `/data:z` (tokenizer pack, expert profile, config) — the same path name as the desktop |
| context | 524288 |
| KV | setup's default |
| vision | **cpu** (`VISION=cpu`) |
| model name | `inkling-2-mini-iq3_s` (LiteLLM → `http://strata:8080/v1` as `inkling-2-mini-gsq-rco-iq3_s`) |

**Weights are already on disk — no download.** The ISTA GSQ-RCO IQ3_S shards, the
`Inkling-2-Mini-Vision-v2.strata` shard and the `dflash2.safetensors` sidecar sit
under `/models/inkling` (host `$LLAMA_MODELS_DIR/inkling`); `MODEL_PATH` points at
that dir, so `FAMILY=inkling-2-mini` setup finds everything in place.

**Free the card before the first start.** llama-swap's resident model holds ~7.3GB
of the 8GB, so stop it first (it also hands back its RAM):

```bash
cd ~/Projects/dockerfiles
git pull --ff-only
mkdir -p /var/mnt/data/llama/strata
podman-compose -f ai/compose.yml --profile laptop stop nvidia_llama_swap
podman-compose -f ai/compose.yml --profile laptop_strata up -d laptop_strata
podman logs -f laptop_strata   # minutes of expected silence: tokenizer pack, config, model load
```

A later blanket `--profile laptop up -d` also starts `nvidia_llama_swap`; keep it stopped
(or free the card first) — see co-residency below.

First-boot checks, in order: `curl -s 127.0.0.1:8080/health`; the log reports the RTX 5070
(same podman CDI fallback as the desktop); `/v1/models` (informational — the LiteLLM entry
pins `inkling-2-mini-gsq-rco-iq3_s`); a completion from inside the LiteLLM container (a
`403 ... not allowed` means `STRATA_ALLOWED_HOSTS` lost its entry); a **real 1280px
image**; the gateway after ~30-60s; `free -h` for the resident footprint.

**Co-residency: free the card before any llama-swap load.** While `strata` is resident
it holds ~7-8GB of the card, so `gemma-4-26b-a4b` / `gemma-4-e4b` loads on `:8081`
need the card first: `podman-compose -f ai/compose.yml --profile laptop stop
laptop_strata`. The retired strata-poly answered `POST :8080/api/models/unload`; the
upstream image's support for that endpoint is **unverified** — treat stopping the
container as the path until it is proven. The reverse direction is the same: unload
`:8081` before a request to `:8080`.

The Tiel-era A/B (2026-10-19: strata-poly deep decode ~90% faster than llama.cpp at
equal correctness) is history with the model, not a current number; it lives in git
history (the `ai/plans/strata-laptop-tiel.md` runbook was removed 2026-12-04).

## Whisper ASR (whisper.cpp, CPU)

Local speech-to-text is one off-the-shelf container running **whisper.cpp**'s
`whisper-server` on the **CPU**, with **large-v3-turbo**. No local build, no submodule, no
diarization. Service `whisper_cpp` in `ai/compose.yml`, profiles `laptop`, `server_home`
and `server_work` — it runs on both machines and in both desktop profiles. Container
`whisper_cpp`, host `:8083` → container `:9090`.

| | |
|---|---|
| image | `ghcr.io/ggml-org/whisper.cpp:main` (**1.15 GB**, off-the-shelf) |
| service / profiles | `whisper_cpp` — `laptop`, `server_home`, `server_work` |
| model | `$LLAMA_MODELS_DIR/whisper/ggml-large-v3-turbo.bin` (**1.62 GB**), mounted `:z,ro` at `/models` |
| command | `whisper-server -t 8 -m /models/ggml-large-v3-turbo.bin --host 0.0.0.0 --port 9090 --request-path /v1/audio --inference-path /transcriptions --convert` |
| API | `POST /v1/audio/transcriptions` on host `:8083` |

```bash
export LLAMA_MODELS_DIR=/var/mnt/data/llama/models
podman-compose -f ai/compose.yml --profile laptop up -d whisper_cpp
```

On the desktop both profiles can run at once:
`podman-compose -f ai/compose.yml --profile strata --profile server_work up -d`. The container does not download weights — fetch the GGUF
once with upstream's script and put it under `$LLAMA_MODELS_DIR/whisper/`:

```bash
cd "$LLAMA_MODELS_DIR/whisper"
sh download-ggml-model.sh large-v3-turbo   # upstream script from whisper.cpp's models/
```

Verify, then transcribe directly. Health lives **under the request path** (`/health` is 404):

```bash
curl -s 127.0.0.1:8083/v1/audio/health          # {"status":"ok"}
curl -s http://127.0.0.1:8083/v1/audio/transcriptions \
  -F "file=@/path/to/audio.mp3" -F "response_format=json"
```

`--convert` lets the server take compressed input (mp3 and friends) and convert it with
ffmpeg inside the image; `response_format` also accepts `text`, `srt` and `vtt`.

**STT bypasses LiteLLM since 2026-12-04.** Both gateway configs dropped `whisper` and
`lfm3-transcribe`; Hermes points `stt.openai.base_url` at `http://localhost:8083/v1`
directly (model `whisper`, no API key — the standalone server accepts any model id).
`whisper_cpp` still serves `whisper-server` on `:9090` inside the compose network; every
client can call `:8083/v1/audio/transcriptions` directly.

**Measured on the CPU (Core Ultra 9 285H, `-t 8`, warm):**

| test | result |
|---|---|
| 60 s clip, 3 rounds | **18.5-20.6 s** |
| 10-minute clip | **171 s** (~17 s per minute of audio) |
| 60 s clip, `-t 4` | ~30 s |
| 60 s clip, `-t 16` | regresses — 8 threads is the tuning point on this hybrid P/E CPU |

**No diarization.** whisper.cpp has no speaker labelling and this stack adds none. Long
recordings that need speakers still go through the sherpa-onnx path in Hermes; do not
promise diarization from this service.

**STT is CPU-only on every machine.** The desktop's `server_work` profile no longer gives
the 5070 Ti to whisper: the card is free for other work and transcription runs on the CPU
alongside Strata. Gemma and LFM3 can transcribe on the iGPU but are **not default STT**:
Gemma has a 30 s clip limit; LFM3 is fast on short clips (1.5 s / 11 s, 6.3 s / 48 s)
but collapses on long files (257 words vs whisper.cpp's 1,866 in 10 min). LFM3 is on request only and is exposed as `lfm3-transcribe`; `whisper_cpp` stays the default.
Key points: `Knowledge_Nest/Agent/Configuration/STT.md`.

**Retired 2026-12-04: `whisper-pro-asr`, and the Intel SYCL variant.** The old stack —
submodule `ai/Whisper-Pro-ASR`, `ai/Containerfile.whisper_intel` (4.7 GB),
`ai/Containerfile.whisper_nvidia` (10.9 GB), `ai/whisper.yml`, `ai/whisper.env`, the
`DIARIZATION_HF_TOKEN`/pyannote setup and the OpenVINO weights — is retired; git history
retains it. whisper.cpp's Intel SYCL image (`ghcr.io/ggml-org/whisper.cpp:main-intel`) was
evaluated and rejected: **~21.9 s per 60 s clip** on the Arc iGPU against **18.5 s** on the
CPU, 21.95 s on the SYCL-CPU path, plus a flaky segfault; its 9.78 GB image and cache volume
were deleted. Do not rebuild either stack.

## Architecture

```
agents ──> LiteLLM :4000 ──┬──> llama-swap :8081 ──> llama-server (laptop primary GPU)
           (model names,    │
            routing)        └──> llama-swap :8082 ──> llama-server (laptop iGPU)

agents ──> LiteLLM :4000 ──> strata-poly :8080       (laptop, RTX 5070, resident)
agents ──> LiteLLM :4000 ──────> Strata :8080        (desktop, 5070 Ti)
```

LiteLLM forwards a requested model name to whichever engine owns it. On the laptop,
llama-swap spawns and kills one `llama-server` per model on demand and unloads after an
idle TTL; strata-poly is one long-resident process, as on the desktop. **The 8GB card is
shared: only one of the two dGPU engines can hold it at a time** — unload strata-poly
(`POST :8080/api/models/unload` with a JSON body: `-H 'Content-Type: application/json' -d '{}'`)
before llama-swap loads anything, and unload llama-swap
(`POST :8081/api/models/unload`) before a request to strata-poly.

## Use the model names

Direct names, no aliases. The laptop and the desktop serve different names — a shared
`~/.hermes/config.yaml` points at whichever box it is talking to.

| name | machine | engine | for |
|---|---|---|---|
| `qwen3.8-flash-next` | desktop | Strata, 5070 Ti, 262K, Swift 1.5 weights | main agent, delegation, vision (CPU encoder), anything user-facing |
| `tiel-coder-35b` | laptop | **strata-poly** (resident), RTX 5070, 131K, Q3_K_XL, vision on CPU | **deprecated 2026-10-26** — removed from LiteLLM and every Hermes role; the engine still serves `:8080` directly, and the llama.cpp entry on `:8081` remains a manual fallback |
| `gemma-4-26b-a4b` | laptop | llama-swap, RTX 5070, MTP, vision, 131K, N=27 | on-demand alternative (GPU vision, 35.0 t/s deep); nothing routes to it by default |
| `gemma-4-e4b` | laptop | llama-swap, RTX 5070, MTP, 128K | on-demand fallback (fast, vision, audio); nothing routes to it by default |
| `embeddinggemma-2` | laptop | llama-swap, Arc iGPU | embeddings |
| `gemma-4-e2b` | laptop | llama-swap, Arc iGPU, 32K, Q4_K_M, `--reasoning off`, vision | on request only (`ttl: 600`); no Hermes role uses it and no LiteLLM entry since 2026-12-04 |
| `lfm3-omni-2b` | laptop | llama-swap, Arc iGPU, 32K, Q8_0, audio+vision | on request only (`ttl: 600`); no Hermes role and no LiteLLM entry since 2026-12-04 (small roles went to `hy4-flash` on OpenCode Go); audio measured but not default STT (long files collapse) |
| `qwen4-35b-a3b` | laptop | Strata 0.2.27 q4-lite, RTX 5070 8GB + RAM offload, `UD-IQ4_XS`, 524288 ctx, `KV=int8`, engram shard on SSD, `VISION=cpu` with `mmproj-BF16.gguf`, MTP auto | **wired 2026-12-04, not started** — replaces Inkling 2 Mini in `laptop_strata`; gateway route is laptop-only; 0.2.27 notes a UD-GGUF + vision load limit in the app (#7905) |
| `glm-5.3-flash` | **OpenCode Go** (cloud) | `https://opencode.ai/inference/go/v1`, capped 262K/32K | cloud fallback for `qwen3.8-flash-next` on both machines |
| `deepseek-v4.1-flash` | **OpenCode Go** (cloud) | same endpoint, capped 262K/32K | second hop for `qwen3.8-flash-next` on both machines |
| `mimo-v2.6-flash` | **OpenCode Go** (cloud) | same endpoint, capped 262K/32K | `web_extract` target, `gemma-4-e2b`'s fallback; cheapest Go model |
| `whisper` | both | whisper.cpp (`whisper_cpp`), large-v3-turbo, CPU | default STT via `:8083/v1` (no gateway entry since 2026-12-04) — no diarization |
| `lfm3-transcribe` | laptop | LFM3-Omni-2B Q8_0, Arc iGPU | **removed from LiteLLM 2026-12-04**; LFM3 still loadable on request in llama-swap, not default STT |

Both LiteLLM configs carry the three OpenCode Go entries; the desktop's LiteLLM serves
`qwen3.8-flash-next` locally plus the Go entries — the cloud Anthropic/Gemini entries were
dropped with the llama.cpp migration. Fallback chains live in
`AGENTS.md § OpenCode Go entries`.

```bash
curl -s localhost:4000/v1/chat/completions \
  -H "Authorization: Bearer $LITELLM_MASTER_KEY" -H 'Content-Type: application/json' \
  -d '{"model":"qwen3.8-flash-next","messages":[{"role":"user","content":"hi"}],"max_tokens":400}'
```

## What runs where (laptop)

| device | port | models | role |
|---|---|---|---|
| RTX 5070 8GB | 8080 | `strata-poly` → `tiel-coder-35b` (resident, 131K, UD-Q3_K_XL, vision on CPU) | direct-only since 2026-10-26; the model is deprecated and no longer gateway-routed |
| RTX 5070 8GB | 8081 | llama-swap: `tiel-coder-35b` (MTP, vision on CPU, 131K, ttl 0 — **manual fallback**), `gemma-4-26b-a4b` (MTP, vision, 131K, on-demand), `gemma-4-e4b` (MTP, vision, 128K, on-demand) | the llama.cpp tier; everything the user waits on while strata-poly is unloaded |
| Arc Pro iGPU | 8082 | `embeddinggemma-2` (embeddings) | embeddings |
| CPU | 8083 | `large-v3-turbo` (whisper.cpp, `whisper_cpp`) | STT — CPU, no diarization |

Only **one** dGPU engine is resident at a time: strata-poly holds the card until
`POST :8080/api/models/unload`, and any llama-swap load evicts everything else (~15-30s
swap, which llama-swap cannot initiate against strata-poly).

### Weights on the laptop (manual, into `$LLAMA_MODELS_DIR`)

- `gemma-4-26B-A4B-it-qat-UD-Q4_K_XL.gguf` (14.25GB), `mmproj-F16.gguf` (1.19GB — the
  projector, from the same `gemma-4-26B-A4B-it-qat-GGUF` repo) and
  `mtp-gemma-4-26B-A4B-it.gguf` (252MB) — the main dGPU model. Verify sha256 after
  downloading; a truncated GGUF fails at load, not at download.
- `gemma-4-E4B-it-qat-UD-Q4_K_XL.gguf` + `gemma-4-e4b-qat-mmproj-F16.gguf` +
  `mtp-gemma-4-E4B-it.gguf` — the on-demand fallback.
- `Tiel-Coder-35B-A3B-MTP-UD-Q3_K_XL.gguf` (17.2GB) + `mmproj-BF16.gguf` (903MB, from the
  `peculiar-ragdoll/Tiel-Coder-35B-A3B-GGUF-MTP` repo) — **strata-poly's model**: setup
  matches these names exactly and verifies SHA-256 against its pinned revision, so keep
  them as downloaded. The GGUF carries its own draft block, so no separate MTP file is
  used by poly. `tiel-coder-35b-mmproj-BF16.gguf` is the same projector under the name
  the llama.cpp fallback entry mounts.
- `Qwen3.6-35B-A3B-UD-Q3_K_XL.gguf` (17.2GB) + `qwen3.6-35b-mmproj-F16.gguf` (899MB) —
  **kept on disk, unwired**: lost the 2026-10-18 A/B to tiel (agentic task time, image OCR).
  To re-test, add a llama-swap entry; nothing else needs to change.
- `embeddinggemma-2-Q8_0.gguf` — embeddings, the only iGPU model.
- Deleted 2026-10-18 (re-downloadable if ever wanted back): the Tiel-Coder-35B and both
  LFM2.5-24B GGUFs.

## What runs where (desktop)

| device | port | model | role |
|---|---|---|---|
| 5070 Ti 16GB | 8080 | `qwen3.8-flash-next` (Strata, Swift 1.5 IQ2_XS, 262K, vision on CPU, `k8v4` KV) | everything — the only inference engine on the box |
| 7900 XTX 24GB | — | — | display only; Strata's container is CUDA-only and cannot mix vendors |
| CPU (Core Ultra 9 285H) | 8083 | `large-v3-turbo` (whisper.cpp, `whisper_cpp`) | STT — CPU, desktop `server_home` / `server_work` only |

Strata never swaps models: the expert arena is page-locked in RAM and stays there, which
is why the desktop has one model where the laptop has four.

## Key findings

The short version. Measurements and reasoning are in [`AGENTS.md`](AGENTS.md).

- **A 35B runs on an 8GB card** via `--n-cpu-moe`, which keeps Mixture-of-Experts weights
  (~90% of the file) in system RAM while attention and KV stay on the GPU.
  `qwen3.6-35b` → **991 t/s prefill, 46.3 t/s decode, 128K context, ~7275 MiB**.
- **A dense 9B runs MTP at 64K** — `qwen3.5-9b` → **1936 t/s prefill, 57.3 t/s decode,
  66.8 t/s deep, 7580 MiB**, 84% draft acceptance at depth. 64K context fits with MTP;
  128K does not (VRAM ceiling). 52% faster deep than qwen3.6-35b, 4/4 tools, 4/4 quality.
- **128K is the default**, validated on a real 118,018-token prompt. Buy context headroom by
  lowering `--ubatch-size`, never by raising `--n-cpu-moe`: at 96K the two routes were
  measured head to head and ubatch cost **zero** decode while N cost 2.3%.
- **Q4_K_M is the quant floor here.** Both a smaller K-quant (Q3_K_XL) and an i-quant
  (IQ4_XS) lose on decode despite reading fewer bytes: dequantisation cost on this
  AVX2-only CPU outweighs the saving.
- **MTP is the biggest single win on this box: 1.53x decode at 6.5K, 2.59x at 58K.**
  Published MoE figures (1.17-1.40x) badly understate it, because they were measured on
  fully-GPU-resident models that had no batching slack left. With experts on the CPU there
  is a 14x gap between prefill and batch-1 decode, and MTP collects it. Use
  `--spec-draft-n-max 2`; **3 is not lossless on this build**.
- **`--ubatch-size` is the dGPU's context lever.** 2048 gives peak prefill (1323 t/s) at 64K;
  1024 is what makes 128K fit, costing ~25% prefill and no decode.
- **`--load-mode none` beats mmap** when experts are CPU-resident — llama.cpp says so on
  every load, and it is right (+decode, +prefill, no cold-start penalty).
- **`gemma-4-26b` runs MTP too** (+9% decode), and there it *frees* VRAM rather than costing
  it: offloading the experts to make room releases more than the 462 MB draft head uses, so
  the MTP config is both faster and has 3x the vision headroom of the one it replaced.
  Gemma's MTP head is a **separate `--model-draft` file**; Qwen3.6's is bundled.
- **Decode is two different numbers.** Generation from a short prompt is much faster than
  generation continuing from a large one. Judge an agent tier on the latter — it is what a
  Hermes turn actually does.
- **Fewer, faster CPU threads win.** `--threads 6` pinned to the P-cores beats the default
  16 by ~5% and beats 12 or 14 threads by ~40%. Prefill is unaffected.
- **`--n-cpu-moe` is cheap without MTP and expensive with it** — and non-linear: N=36 costs
  3.3 t/s more than N=35. Buy VRAM headroom from `--ubatch-size` first.
- **Splitting the model across both GPUs with Vulkan was tested and rejected**: the iGPU
  does beat the CPU at expert work (+24%), but leaving CUDA for Vulkan costs 67% first.
- **Text tests will not catch a vision crash.** Always send a real image after retuning.
- **At the small end, prefer dense over MoE** — expert gathers are inefficient on the Arc.
- **MTP is a LOSS on the iGPU** (-25% deep on the retired `gemma-4-e2b`) even though it is the biggest
  win on the dGPU. The dGPU has CPU-offloaded experts with batching slack; the Arc is
  GPU-resident and bandwidth-bound, so speculative verification costs more than it saves.
  It also *improves* the shallow number, so judging on `decode` would ship a regression.
- **iGPU KV is `f16`, not `q8_0`** — taken for precision, not speed: the +4% was inside
  noise, but f16 is never worse and its 2x cost is system RAM, which is free on that tier.

## Check it works

The benchmark harness lives in a separate repo:
[amidg/llm-benchmarking](https://github.com/amidg/llm-benchmarking).

```bash
git clone git@github.com:amidg/llm-benchmarking.git
cd llm-benchmarking
export LITELLM_ENV=~/Projects/dockerfiles/ai/litellm.env

./smoke.py          # every tier, every model, vision, approval shape
./smoke.py --quick  # just show what is loaded where

./llmbench.py --models tiel-coder-35b gemma-4-26b-a4b --tests all
```

On the **desktop**, llama-swap is not on :8081 — the local model is Strata on :8080, so
either edit `TIERS` in `smoke.py` or drive it directly:
`llmbench.py --endpoint http://localhost:8080/v1`. Gateway checks are unaffected (LiteLLM
is :4000 on both machines).

## Files

| file | what |
|---|---|
| `compose.yml` | compose: laptop llama-swap instances, desktop Strata, `whisper_cpp`, LiteLLM, postgres |
| `llama-swap-nvidia.yaml` | laptop primary GPU |
| `llama-swap-intel.yaml` | laptop secondary GPU (iGPU) |
| `litellm-config.laptop.yaml` | laptop gateway: local + remote model names |
| `litellm-config.desktop.yaml` | desktop gateway: `qwen3.8-flash-next` → Strata, Go fallbacks + embeddings; no STT entry since 2026-12-04 |
| `Strata/` | git submodule — the desktop inference engine (pinned release tag) |
| `whisper.yml`, `Containerfile.whisper_intel`, `Containerfile.whisper_nvidia`, `Whisper-Pro-ASR/`, `whisper.env` | **retired 2026-12-04** — the old whisper-pro-asr stack; not deployed |
| `litellm.env` | secrets (gitignored) |
| `AGENTS.md` | **rules, rationale, learnings — read before editing any config** |

Configs deliberately carry **no comments**; all rationale lives in `AGENTS.md`.

## Troubleshooting

**Config edit had no effect.** Editing a bind-mounted file replaces its inode, so the
container keeps the old one. `podman restart llama_swap_nvidia`.

**Connection reset / container shows `(unhealthy)`.** `localhost` resolves to `::1` but
llama-server binds IPv4. Use `127.0.0.1`.

**Empty response right after `up`.** LiteLLM still starting (~30-60s — poll
`/health/liveliness`), or the Arc is JIT-compiling SYCL kernels on a cold cache (one-time,
took 4m32s once; the `intel_sycl_cache` volume prevents a repeat).

**Blank `content` with filled `reasoning_content`.** Thinking model, budget ran out. Raise
`max_tokens` to 400+.

**Answers text fine but dies on images.** The laptop dGPU's `gemma-4-26b-a4b` carries a
projector (as does the desktop's `qwen3.8-flash-next`), so an image request is expected to
work there. The failure mode to know is the opposite one: a config that passes every text
test can still kill the server on a real image when VRAM headroom cannot fit the vision
encoder's buffer — test with a generated 1280px image, not a 1×1 PNG.

**A single-model `llmbench` run reports nonsense prefill on rounds 2+.** The prompt is
byte-identical every round, so it hits the server-side prompt cache, `prompt_n` collapses
to ~4 tokens and `prefill_tps` becomes noise (round 1 is the only valid one). Always pass
**two or more** `--models` — alternating flushes the cache. This has looked like a
performance regression twice.

**Never port llama.cpp tuning between the laptop and the desktop.** The desktop no longer
runs llama.cpp — there is no `--n-cpu-moe`, `--ubatch-size` or `--threads` to copy, and
Strata's memory model (VRAM expert cache + 40GiB pinned RAM arena + n-gram table on the
SSD) is not llama.cpp's. Laptop flags are laptop flags.

**Strata is silent for a long time on first start** (`strata` on both machines). The setup
pass fetches/unpacks what it needs (the desktop's MTP draft and pack; the laptop's tokenizer
pack) and loads the model before the port opens — minutes, not seconds. Watch
`podman logs -f strata`; both images' healthcheck allows a `--start-period=600s` for
exactly this reason.

**Strata dies with a memlock error.** Both services must run with `ulimits.memlock: -1` —
the desktop arena and the laptop's poly working set are both pinned. `podman inspect
strata --format '{{.HostConfig.Ulimits}}'` confirms it.

**"Unable to start: database is locked" on `podman-compose up` with `--build`.** A build
and a running container race on the same image tag; `podman-compose build strata` first,
then `up -d`.

**iGPU model will not load.** Check `free -h` — the Arc allocates against `MemFree`, not
reclaimable `MemAvailable`, so a full page cache looks like exhaustion.

**llama-swap loads fail while `strata` (strata-poly) is resident.** Not a bug — two engines,
one 8GB card. Unload strata-poly (`curl -s -X POST -H 'Content-Type: application/json' -d '{}' 127.0.0.1:8080/api/models/unload`) before
any llama-swap model loads, and unload llama-swap (`POST 127.0.0.1:8081/api/models/unload`)
before a request to `:8080`.

```bash
podman ps
podman logs --tail 30 llama_swap_nvidia
podman logs --tail 30 strata
curl -s 127.0.0.1:8081/v1/models | jq '[.data[]|{id,status:.status.value}]'
curl -s 127.0.0.1:8080/health
nvidia-smi --query-gpu=memory.used,memory.total --format=csv
free -h
```

## Reaching the gateway from a libvirt VM

LiteLLM binds to loopback only:

```bash
sudo iptables -t nat -I PREROUTING -i virbr0 -p tcp --dport 4000 -j DNAT --to-destination 127.0.0.1:4000
sudo sysctl -w net.ipv4.conf.virbr0.route_localnet=1
```
