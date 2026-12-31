# AGENTS.md — local LLM stack

Durable operating instructions for future agents. Read before editing any config. This file
is deliberately not a changelog: it records how the stack is run, which engine belongs on
which hardware, the limits, and how to judge a measurement. It should not need daily edits.

- Numbers: [`MEASUREMENTS.md`](MEASUREMENTS.md) — Laptop / Desktop tables.
- History, rejected options and older evaluations: the `Laptop Tuning/Strata Tuning.md` page
  in the Obsidian vault (Historical references). Older dated rationale remains recoverable
  from git history.
- Runbook and download steps: [`README.md`](README.md).
- Working flags: the `*.yml` / `*.yaml` files. Configs carry **no comments**; rationale goes
  in the `Strata Tuning.md` archive, never next to the flag it explains.

## Where each engine runs

The configs are the source of truth for current flags. This table is the stable mapping.

| machine / hardware | engine | container (compose profile) | host port | what it serves |
|---|---|---|---|---|
| desktop, RTX 5070 Ti 16 GB + 96 GB RAM | Strata CUDA (`0.2.29-cuda13`, q4-lite engine) | `strata_nvda` (`strata`) | 8081 → 8080 | `qwen4-35b-a3b` = Swift Qwen4 GSQ-RCO-IQ3_S, 524288 ctx, `KV=int8`, `VISION=cpu`, MTP on the file's `blk.40` |
| desktop, 7900 XTX 24 GB (drives the display) | Strata HIP (image pinned in `compose.yml`) | `strata_hip` (`server_work`) | 8080 | `qwen3.8-flash-next` = Swift 1.5 IQ3_S, 524288 ctx, `KV=k8v4`, `VISION=cpu`, 48 GiB arena pin, 4096 MiB VRAM reserve |
| laptop, RTX 5070 8 GB + host RAM | Strata CUDA (dedicated `strata_laptop` service) | `strata_laptop` (`strata_laptop`) | 8081 → 8080 | `qwen4-35b-a3b-laptop` = Swift Qwen4 GSQ-RCO-IQ3_S, 524288 ctx, `KV=int8`, `VISION=cpu`, `DRAFTING=mtp` |
| laptop, RTX 5070 8 GB | llama.cpp via llama-swap, on demand | `llama_swap_nvidia` (`nvidia_llama_cpp`) | 8081 | `gemma-4-26b-a4b`, `gemma-4-e4b`; **mutually exclusive with local `strata_laptop` on :8081**; supports `POST /api/models/unload` with a JSON body |
| laptop, Arc Pro iGPU | llama.cpp via llama-swap | `llama_swap_intel` (`laptop`) | 8082 | `embeddinggemma-2` resident, `gemma-4-e2b` / `lfm3-omni-2b` on request |
| both, CPU | whisper.cpp | `whisper_cpp` (`whisper`, in all profiles) | 8083 | STT; Hermes calls it directly, **not** through LiteLLM |
| both | LiteLLM gateway | `litellm` (laptop) / `litellm_server` (desktop) | 4000 | aliases, retries and fallbacks from `litellm-config.{laptop,desktop}.yaml` |
| cloud | OpenCode Go | — | `https://opencode.ai/inference/go/v1` | `hy4-flash`, `deepseek-v4.1-flash`, embedding fallback, small auxiliary roles |

Gateway aliases: desktop `qwen4-35b-a3b` → `strata_nvda:8080`, `qwen3.8-flash-next` →
`strata_hip:8080`; laptop declares `qwen4-35b-a3b-laptop` → its local
`strata_laptop:8080`. Both NVIDIA services now serve the same Swift Qwen4 GSQ-RCO IQ3_S
weights (ukisai's Swift derivative of Qwen4-35B-A3B, quantized with ISTA's IQ3_S per-tensor
allocation) at 524288 ctx, `KV=int8`, `VISION=cpu`, with the in-file `blk.40` MTP draft and
Control's IQ3_S `STRATA_SPEC_COST=1`. The served id is `qwen4-35b-a3b-gsq-rco-iq3_s` on both,
so both LiteLLM `model:` fields moved with the quant. The laptop keeps a dedicated
`strata_laptop` service (same image as desktop `strata_nvda`) because port 8081 is shared:
on it the laptop runs either `strata_laptop` or `llama_swap_nvidia`, never both.
`qwen3.8-flash-next` deliberately names Swift weights — do not rename it without the user.

`comfyui` owns the 5070 Ti eGPU and is mutually exclusive with `strata_laptop` (never start
both — they share the eGPU and the 20 g-class memory budget; `strata_laptop` stays stopped
while `comfyui` is up). Its OpenAI-compatible endpoint is `http://comfyui:8188/v1` with model
id `qwen-image-2.1-turbo`; OpenDesign's `custom-image` provider calls it, so `comfyui` stays
in `OD_ALLOWED_INTERNAL_HOSTS`. Custom nodes and the `gguf` package live in
`/var/mnt/data/comfyui` (`custom_nodes/`, `venv/`); the workflow is in `ai/comfyui/`.

## Invariants — do not cross these without a measured reason

- **Arena pin ≤ 48 GiB.** 40 GiB is the normal desktop contract; the HIP profile currently
  uses 48. Past 48 GiB the model streams from SSD at single-digit tok/s. `ulimits.memlock: -1`
  is mandatory for the pinned arena.
- **Keep the 4096 MiB VRAM reserve on the 7900 XTX** — it drives a desktop session. Never
  share `/data` between the two Strata profiles: the config filename is family+model, so a
  shared volume overwrites the other profile's setup.
- Strata model directories are mounted writable (`:z`): the engine writes `<shard>.done`
  markers. llama-swap mounts stay read-only.
- `STRATA_ALLOWED_HOSTS` must include every container that calls the engine directly.
- Secrets live only in `ai/litellm.env` (mode 0600, gitignored): `LITELLM_MASTER_KEY`,
  `STRATA_API_KEY`, `OPENCODE_GO_API_KEY`, `DATABASE_URL` with the real Postgres password.
  Compose does **not** interpolate from `env_file` — never build `DATABASE_URL` or set
  `POSTGRES_PASSWORD` from a `${...:-default}` in `compose.yml`.
- Hermes reads the same master key from `~/.hermes/secrets.env`; the two files are synced
  manually. Change both together.
- No config edits to make a benchmark pass. Fix the config for the right reason, then
  re-measure.

## Run and verify

```bash
export LLAMA_MODELS_DIR=/var/mnt/data/llama/models
export STRATA_DATA_DIR=/var/mnt/data/llama/strata
export STRATA_WORK_DATA_DIR=/var/mnt/data/llama/strata-hip

# laptop
podman-compose -f ai/compose.yml --profile laptop --profile strata_laptop up -d --build
# desktop, both engines plus the gateway
podman-compose -f ai/compose.yml --profile strata --profile server_work up -d

curl -s localhost:4000/health/liveliness          # LiteLLM needs 30-60 s to become ready
curl -s localhost:4000/v1/models                  # aliases must match the client pins
curl -s localhost:8081/health                     # Strata engines
curl -s localhost:8080/health
```

Weights are supplied manually into `$LLAMA_MODELS_DIR` (see README). The MTP draft and pack
are engine-managed under the Strata `/data` mount; the engine image is never re-downloaded
after build. Backend changes to HIP require a fresh build/pull and a restart of the gateway.

## What to measure, and how to read it

The harness is `~/Projects/llm-benchmarking` (separate repo, stdlib only). All results belong
in `MEASUREMENTS.md`; do not leave loose numbers in configs or in this file.

- **Judge agent tiers on `deep` decode** — generation after a large prompt — not `decode`
  (shallow, `tg128`-equivalent). They move in opposite directions on some hardware.
- Report prefill (tok/s and prompt-read seconds), deep decode, shallow decode and MTP
  acceptance together. Acceptance explains *why* a number moved.
- **Only compare arms measured in the same session.** Absolute throughput drifts 20-30%
  with load and thermals. Add a same-session control when a run spans minutes.
- Prompt caching corrupts prefill: repeated or prefix-sharing prompts return `prompt_n≈4`.
  `llmbench.py` alternates models to flush it; a single-model sweep must salt prompts and
  reject `cache_n > 0` — `ctx_sweep.py` does this for 4K-500K sweeps.
- Thinking models need `max_tokens ≥ 1200` for `tools`/`quality`. Empty `content` means the
  budget ran out in reasoning, **not** a wrong answer.
- `vision` must use a real 768/1280px image; a 1×1 PNG passes on configs that crash on real
  images.
- `perf-lines 320` ≈ 6.5K tokens; `2100` ≈ 58K; `2800` overflows a 65536 window.
- Strata's response `timings` under-report long prompts: quote the engine log for 120K+
  token reads, not `ctx_tokens`/`prefill_tps`.
- Before promoting any config: `smoke.py`, then `llmbench.py --tests all --rounds 3` —
  tools 4/4, quality no worse than incumbent, approval shape PASS, vision PASS on a real
  image. Run long suites in the background and poll the JSON.

## Change discipline

1. **Keep the current performance tables up to date.** After every benchmark run, or any
   config change that moves a number, update the Laptop/Desktop tables in
   `MEASUREMENTS.md` in the same commit. When a measurement becomes obsolete — retired
   model, rejected config, superseded arm — **move its row to the archive** (`Laptop
   Tuning/Strata Tuning.md`, Historical references), with a one-line reason. Never delete a
   measurement silently.
2. Change one variable per arm; add the isolating arm if a proposal changes two things.
3. Record rejected options as a single bullet in the archive, not a new narrative section.
   Only change this file when topology, engine choice, an invariant or the verification
   procedure actually changes.
4. Never promote on speed alone — tool calling, structured output, long-context retrieval
   and vision must be no worse.
5. Check memory headroom *after* a full-size prompt, not at idle; a config that loads is not
   a config that survives the workload.

## Quick diagnostics

```bash
curl -s localhost:4000/health/liveliness
curl -s localhost:4000/model/info | jq '.data[].model_name'
curl -s localhost:8081/health && curl -s localhost:8080/health
curl -s localhost:8080/metrics | jq '.engine | {arena_mib, expert_cache_mib, vram_free_mib}'
podman logs --tail 50 strata_nvda
podman logs --tail 50 strata_hip
podman logs --tail 50 litellm_server
free -h                         # iGPU "VRAM" is host RAM
```
