# AGENTS.md — local LLM stack

Everything non-obvious about this stack lives here. Read before editing any config.

> **Current names (2026-12-04):** desktop profile `strata` (was `server_home`) runs service
> and container `strata` — NVIDIA Qwen4 — on host :8081; `server_work` runs service and
> container `strata_hip` on :8080; the laptop service and container are `laptop_strata`
> (was `strata_laptop` / `strata`) on :8080. `x-strata` is the shared compose anchor.
> Older sections below keep the pre-rename names as history.

## Document structure — where things belong

| file | contains | audience |
|---|---|---|
| `README.md` | how to run it, endpoints, a handful of headline numbers | humans |
| `AGENTS.md` | **all rules, rationale and accumulated learnings** | agents + whoever edits configs |
| `*.yml`, `*.yaml` | **working config only — no comments** | the runtime |

**The benchmark harness is not in this repo.** It lives in
[amidg/llm-benchmarking](https://github.com/amidg/llm-benchmarking) — see
[Benchmarking](#benchmarking) below before measuring anything.

**Configs carry no comments by design.** Rationale rots when it sits next to the flag it
explains; it gets copied, contradicted, and never re-measured. If a setting needs
justifying, justify it here with the measurement that produced it. If you change a tuned
value, update the table here in the same commit.

## Hermes and OpenCode Go (2026-12-03)

Hermes now reaches OpenCode Go through its built-in `opencode-go` provider. LiteLLM keeps
the local models plus `hy4-flash` and `deepseek-v4.1-flash` only for graphify and for the
qwen/gemma failover. The default profile stays on `qwen3.8-flash-next` via LiteLLM;
`web_extract` and delegation use the built-in. Router fallbacks: qwen -> hy4, gemma -> hy4,
hy4 -> deepseek. `glm-5.3-flash` was removed. Graphify watches use `hy4-flash` via LiteLLM.

`~/.hermes` has one tracked `config.yaml` (no per-machine symlink); `config.laptop.yaml`
and `config.desktop.yaml` are gone, and `task deploy` no longer links a config. Secrets are
in `~/.hermes/secrets.env` (still VC'ed in the private Hermes repo); `.env` and
`profiles/inext/.env` are symlinks to it. `ai/litellm.env` is now a physical 0600 file in the
public repo, explicitly gitignored, holding only the gateway's keys. Hermes reads
`LITELLM_MASTER_KEY` directly; the `HERMES_CUSTOM_LOCALHOST_4000_API_KEY` alias is gone from
configs and secrets.env. The two files share the master key by manual sync — change both.

**LiteLLM and Postgres credentials live in `ai/litellm.env` only (2026-12-04).** It now carries
`DATABASE_URL` with the real `POSTGRES_PASSWORD`, and both `postgres` and `base_litellm` in
`ai/compose.yml` load it via `env_file`. Compose interpolation must never build
`DATABASE_URL` or set the Postgres password from `${POSTGRES_PASSWORD:-litellm}` — compose does
not read `env_file` for interpolation, so a plain `podman-compose up -d` baked the 7-character
default into the URL while the existing Postgres volume kept the 64-character secret. Result:
Prisma migration died on password auth and `litellm` exited 2, taking :4000 down. Verified after
the fix: both containers recreated from litellm.env, zero auth failures, `/v1/models` 200 with
all 8 entries.

**Embedding fallback: `embeddinggemma-2` → `gemini-embedding-2` (2026-12-04).** Both gateways
carry a Go-hosted embedding deployment at `https://opencode.ai/inference/go/openai/v1` (note the
`openai/v1` path — chat models use `/go/v1`) with `api_key: os.environ/OPENCODE_GO_API_KEY`.
`extra_body: {dimensions: 768}` is load-bearing: without it Gemini Embedding 2 returns 3072 dims
and would not fit Mnemosyne's frozen 768-dim vec0 tables; a plain `dimensions: 768` litellm_param
is ignored, `extra_body` is not. Measured 300–670 ms, `cost: 0` / `billing_source: go-plus`
(rolling 1%, weekly 14%, monthly 7%); Go's catalog lists `text-embedding-3-small`,
`qwen3-embedding-8b`, `gemini-embedding-2` — Qwen3 took 9.2 s and is not used. Fail-fast on the
primary: `timeout: 5`, `DefaultRetries: 0`, `allowed_fails_policy` zeros, `cooldown_time: 60`;
forcing `llama_swap_intel` down returned `model=gemini-embedding-2` with 768 dims, and the
primary resumed at ~180 ms after restart. Caveats: Go no longer needs `x-opencode-session` for
embeddings but UA identity does apply; Mnemosyne's EmbeddingGemma query/doc prefixes are still
sent to Gemini, so mixed-backend vectors are not perfectly comparable; memory text leaves the
box on fallback.

## Architecture

Two machines. The laptop's `laptop` profile runs the Arc iGPU llama-swap, LiteLLM and
**one resident strata-poly process**; STT default is `whisper_cpp` on the CPU on both
machines (LFM3 audio is on request only, never the default after long-file collapse); the RTX 5070 llama-swap is manual (`--profile
nvidia_llama_cpp`) since 2026-10-20. The desktop runs two independent Strata processes at once: `strata`
(profile `strata`, 5070 Ti CUDA, Qwen4-35B-A3B) and `strata_hip` (`server_work`, 7900 XTX HIP,
Swift 1.5 `qwen3.8-flash-next`, plus `whisper_cpp` on the CPU). They own separate
containers and host ports (8081 and 8080); `ai/server_start.sh` was removed 2026-12-04.
Start both with `podman-compose -f ai/compose.yml --profile strata --profile server_work up -d`.
Each advertises only what its device can run.

| config | container | device | port | models |
|---|---|---|---|---|
| `llama-swap-nvidia.yaml` | `llama_swap_nvidia` | RTX 5070 8GB (laptop) | 8081 | `gemma-4-26b-a4b` (MTP, vision + mmproj, 131K, N=27, on-demand), `gemma-4-e4b` (MTP, vision, 128K, qat, q8_0 KV, on-demand fallback) — **not in the `laptop` profile since 2026-10-20; start with `--profile nvidia_llama_cpp`**; `tiel-coder-35b` removed 2026-12-03 |
| `llama-swap-intel.yaml` | `llama_swap_intel` | Arc Pro iGPU (laptop) | 8082 | `embeddinggemma-2` (embeddings only) is preloaded and resident (`igpu`, `ttl: 0`). `gemma-4-e2b` and `lfm3-omni-2b` (Q8_0 + audio/vision projector, 32K) are on request (`igpu_ondemand`, `ttl: 600`); neither carries a Hermes role or a LiteLLM entry since 2026-12-04 — the five small roles moved to `hy4-flash` via OpenCode Go, see [The tiny tier](#the-tiny-tier-arc-igpu) |
| `ghcr.io/niko1221/strata:0.2.27-cuda13` (upstream image) | `strata` (compose service key `strata`, profile `strata`) | 5070 Ti 16GB (desktop) | 8081 → 8080 | `qwen4-35b-a3b` (`FAMILY=qwen4-35b-a3b MODEL=UD-IQ4_XS MODEL_PATH=/models/qwen4-35b-a3b-ud-iq4-xs`, 524288 ctx (gateway cap 491520, matching `qwen3.8-flash-next`), `KV=int8`, `VISION=cpu`, `DRAFTING=auto`, `STRATA_SET=ple-io=direct`, `STRATA_RAM_KEEP_GIB=8`) — runs beside `strata_hip`; gateway name `qwen4-35b-a3b` → `http://strata:8080/v1` |
| `ghcr.io/niko1221/strata:0.2.21-rocm-gfx110x` (upstream, engine 0.1.67) | `strata_hip` (compose service key `strata_hip`) | 7900 XTX 24GB (desktop) — `server_work`, HIP gfx1100, 20GB VRAM cap | 8080 | the same `qwen3.8-flash-next` weights/config (Swift 1.5 IQ3_S), own data dir `/var/mnt/data/llama/strata-hip`; `whisper_cpp` (CPU) runs beside it |
| `ghcr.io/niko1221/strata:0.2.27-cuda13` (upstream image) | `laptop_strata` (compose service key `laptop_strata`) | RTX 5070 8GB (laptop) | 8080 | **Qwen4-35B-A3B UD-IQ4_XS** (`FAMILY=qwen4-35b-a3b MODEL=UD-IQ4_XS MODEL_PATH=/models/qwen4-35b-a3b-ud-iq4-xs`, 524288 ctx, `KV=int8`, `VISION=cpu`, `DRAFTING=auto`, `STRATA_SET=ple-io=direct`, `STRATA_RAM_KEEP_GIB=8`) — wired 2026-12-04, **not started**; pinned 0.2.27 (q4-lite engine 0.1.74, no engine change from 0.2.26); 0.2.27 notes a UD-GGUF + vision load limit in the app (#7905) |

## Strata on the desktop — promoted 2026-10-17, Swift 1.5 weights 2026-10-18

The desktop stopped running llama.cpp. It runs **Strata** (git submodule `ai/Strata`,
pinned to a release tag; built by `podman-compose -f ai/compose.yml --profile server_home up
-d --build` with `CUDA_ARCHITECTURES=120`) serving **Swift 1.5 IQ2_XS** — family `swift`
(`ukisai/Swift-1.5-Qwen3.8-Flash-Next-GSQ-RCO-GGUF`), a 125B-A6B MoE with a ~51B n-gram
(PLE) table and a bundled MTP draft layer.

| | |
|---|---|
| GPU (`server_home`) | 5070 Ti 16GB — that container is CUDA-only (`FROM nvidia/cuda:13.0.0`) |
| GPU (`server_work`) | 7900 XTX 24GB, HIP `gfx1100` (`ghcr.io/niko1221/strata:0.2.21-rocm-gfx110x` (published image; local Dockerfile removed)), **20GB cap** via `VRAM_RESERVE_MIB=4096` — 4GB stay free for the desktop the card drives. Mixed HIP+CUDA in one Strata run remains unsupported upstream, so the 5070 Ti never runs the LLM in this profile; STT is CPU-only (`whisper_cpp`) in both desktop profiles |
| RAM | `STRATA_ARENA_PIN_GIB=40` of 96GB quad-channel in both profiles — **40GB is the maximum**; 48GB only for the documented worst case below. The arena is page-locked, so `ulimits.memlock: -1` is mandatory |
| SSD | `server_home`: `/var/mnt/data/llama/strata` → `/data` (n-gram table, MTP draft, pack, config). `server_work`: the same set under `/var/mnt/data/llama/strata-hip` — the config filename is family+model (`strata-swift-iq2_xs.json`), so a shared dir would hand the 16GB card the work card's 4096 MiB reserve |
| context / KV / vision | `524288` / `k8v4` / **`cpu`** (YaRN ×2; upstream auto-selects it past the trained 262144) (the HIP image builds only the CPU encoder; upstream has no HIP GPU encoder) |
| gateway name | `qwen3.8-flash-next` — desktop LiteLLM → `http://strata:8080/v1`, no API key; the gateway holds the master key |

**Why Strata and not llama.cpp.** No quant of this model fits 16GB VRAM (the smallest
published GGUF is 72.5GB), so it only runs tiered, and Strata is built for exactly that
partition — hot experts in VRAM, the rest of the arena pinned in RAM, the n-gram table on
the SSD. llama.cpp has no equivalent residency model.

**Why Swift 1.5 and not the base model (2026-10-18).** UkisAI's post-train of the same
architecture — ~63% fewer thinking tokens, 1.8× sooner answers, stated <1% quality loss at
xhigh effort — and its IQ2_XS measures *better* KLD than ISTA's IQ2_XS on 7/8 eval sets at
the same arena size. For an agentic harness that pays for every thinking token this is the
best quality/effort trade available, and it costs nothing in memory or speed. Two caveats
that must not be forgotten: the license is **Swift Open License 1.0** (not Apache-2.0 like
the ISTA quants), and Swift ships **its own projector** —
`mmproj-Swift-Qwen3.8-Flash-Next-BF16.gguf`; the base model's mmproj is not reused. Swift's
`Q2_0` is unusable in Strata (its shards split one layer's experts across both files, which
`tools/iq_pack.py` cannot pack yet — upstream #171); the family menu is IQ2_XS / IQ3_XXS /
IQ3_S.

**The 40GB pin is the contract, with one documented exception.** `STRATA_ARENA_PIN_GIB=40`
fits Swift IQ2_XS's ~35.5 GiB arena with margin and keeps the daily-driver desktop free.
The **only** sanctioned step up is **Swift IQ3_XXS at pin 44** (~42.9 GiB arena, KLD 0.240
vs IQ2_XS's 0.341, ~15% slower decode) — inside the 48GB worst case. Everything heavier
(`IQ3_S` 50.3 GiB, Unsloth `UD-Q4_K_XL` 77 GiB, NVFP4 68 GiB) is out of scope: past 48GB
they stream from the SSD, which on this box is the slow mode measured at 7-9 tok/s on
12-16GB cards. **Never raise the pin past 48.** **262K context fits inside that contract** (2026-10-19):
this architecture carries only 12 QSA layers + the draft, so `k8v4` is 13 × 816 B = 10 608
B/token — 262144 tokens of KV is **2.59 GiB** total, of which only the 32K resident window
(332 MiB) is VRAM. Arena stays 33.8 GiB, so the whole pinned set is ≈36.4 GiB. Raising
`--kv-resident` to 65536 would need 664 MiB against the 418 MiB free — rejected.

**Vision runs on the CPU.** `VISION=cpu`, because the engine recommends the GPU encoder
only at ≥23.5GB VRAM (upstream #2406) and this card is 16GB: the CPU encoder frees
~1.1-1.4GB for the expert cache at a 3-5% decode cost. On a 262K-context `k8v4` setup the
VRAM is worth more than the encoder speed.

**The name deliberately does not match the weights.** `qwen3.8-flash-next` names **Swift
1.5** in the desktop LiteLLM config and in every client pin (user decision 2026-10-18).
This is not drift to be "fixed" — it is the published name of the desktop model, and
changing it means touching Hermes and opencode configs outside this repo. Do not rename it
without the user's say-so.

**NVFP4 was evaluated and rejected, despite the 10980XE's AVX-512.** Per `docs/NVFP4.md`
and issue #2347: the NVFP4 packs are 128GB on disk, carry ~63.3GiB of experts, and want
**~80GB of RAM** for the arena — over budget at a 40GiB pin twice over. It also decodes
*slower* than IQ2_XS (114 vs 132 tok/s on a 5090), because FP4 tensor cores accelerate only
the prompt path (`w4a4`, sm_120a). AVX-512 cleared the CPU-side objection (AVX2-only hosts
were refused on 0.1.44/44.1), not the RAM one. Upgrade path if RAM ever goes past ~96GB:
`--family nvfp4 --model NVFP4` — and note decode, not prefill, is what that trade costs.

**Quant mechanics worth keeping.** GSQ-RCO is a family tag, not the only one: `swift` is
the current one, `qwen` the base, `nvfp4` the packs, `coder` the pruned variant. KV is
`k8v4` (fine with Swift packs, and KV streaming works with it from v0.1.40); step down to
`int8` then `q4_0` only if a 262K prompt OOMs — from 64K context up the KV lives in RAM and
is deducted from the resident expert budget.

**Weights are user-supplied, not downloaded.** `GGUF_DIR=/models` with the Swift IQ2_XS
shards under their original names plus `mmproj-Swift-Qwen3.8-Flash-Next-BF16.gguf`. Strata
writes `<shard>.done` checksum markers next to them, so the models dir is mounted writable
(this is also why it is not `:ro` here while every llama-swap mount is). The MTP draft is
the only file Strata fetches itself, into `/data`; the engine is never re-downloaded after
the image build.

**Not yet verified anywhere — the migration was delivered dry, and rollout is manual on
the remote desktop.** The README carries the runbook and the checks: (1) podman CDI wiring
— upstream documents `--gpus all` for Docker and never mentions podman, so
`base_nvidia`'s reservation is the first thing to prove or replace with `nvidia-ctk cdi
generate` + `--device nvidia.com/gpu=all`; (2) the arena actually pinning ~36-40GiB while
the desktop stays responsive; (3) the model id Strata advertises on `/v1/models`, which
must match the LiteLLM `model:` field.

**Known risk, accepted:** port 8080 is published with **no API key**, so anything on the
LAN can reach an unauthenticated OpenAI endpoint. LiteLLM :4000 (master key) is the
supported path; binding 8080 to loopback is the fix if it ever matters.

**The laptop's dead remote entries are gone (2026-10-19).** `litellm-config.laptop.yaml`
used to route `server-qwen3.8-27b` and `server-qwen3.6-35b` at `api.gusev.tech`; neither
existed on the desktop (which serves only `qwen3.8-flash-next`). Both entries and their
`model_group_retry_policy` blocks were deleted, and the commented `fallbacks:` block was
scrubbed to live names. **Consequence, accepted:** the laptop's Hermes still routes aux
roles at `server-qwen3.8-27b`, so those fail once the laptop pulls and recreates LiteLLM —
rewiring `~/.hermes/config.yaml` on the laptop is now urgent, not optional.


### `server_work` — Strata on the 7900 XTX through HIP (2026-10-26)

The second desktop profile. Same engine family and the same Swift 1.5 IQ2_XS config as
`server_home`, built for AMD instead of NVIDIA: `ghcr.io/niko1221/strata:0.2.21-rocm-gfx110x` (published image; local Dockerfile removed) calls
`setup.build_engine_hip()` for `gfx1100` (upstream's own builder: `-DSTRATA_ENABLE_HIP=ON
-DSTRATA_ENABLE_CUDA=OFF -DSTRATA_PREFILL_MMQ=ON`), installs AMD's TheRock `gfx110X-dgpu`
wheels into `.venv` at build time, builds the **CPU** image encoder (there is no HIP encoder
build yet), and copies upstream's `docker-entrypoint.sh` with one addition:
`VRAM_RESERVE_MIB` → `--vram-reserve-mib` on setup.py's setup pass. The patch asserts its
anchor still matches, so an upstream entrypoint change stops the build instead of silently
dropping the reserve.

- **20GB hardcap = `VRAM_RESERVE_MIB=4096`.** The reserve is what `--expert-cache auto`
  leaves free; dense weights, KV and compute buffers live inside the rest. Upstream measured
  **3072** as the value that kept a KDE/Wayland session alive beside a full cache (#560/#516,
  `docs/AMD_HIP.md`), and this card drives the displays, so the upper bound is 4096 — a lower
  value trades the compositor for expert-cache slots. It is a load-time reserve, best-effort
  at runtime (`docs/VRAM_ELASTIC.md` is NVIDIA-only and not a wall).
- **Do not share `/data` between the profiles.** The config path is family+model
  (`strata-swift-iq2_xs.json`) in both engines, so a shared volume would overwrite the home
  config on the first work setup and hand the 16GB card a 4096 MiB reserve (expert cache
  ~6GB instead of ~10GB). `STRATA_WORK_DATA_DIR` defaults to
  `/var/mnt/data/llama/strata-hip`; the pack and MTP draft are duplicated there.
- **The hipBLASLt table is chosen by setup, not by compose.** `hipblaslt_table()` picks
  `tools/hip/gfx1100-hipblaslt-<installed version>.txt` and logs
  `hipBLASLt tuning table: …`; no table for the wheel's hipBLASLt means plain hipBLAS and a
  warning, not a failure (the 43-row `-100401` table is the one measured with IQ2_XS at
  192K/262K, `docs/AMD_HIP.md`). Verify that log line on first boot before judging speed.
- **`STRATA_SCORES_THREAD=1` is now on (promoted 2026-11-05).** Measured on this box
  (engine 0.1.55, IQ2_XS, 262K ctx, `STRATA_ARENA_PIN_GIB=30`, `--ple-io direct`,
  `PARALLEL=1`, 3 rounds, `llmbench.py --tests perf longctx tools quality`):
  deep 85.5 → 94.9 t/s (+11.0%), acc_d 69 → 81%, prefill 1075 → 1086, longctx prefill
  1219 → 1248, tools/quality 4/4, RSS unchanged (~39 GiB). `STRATA_SH_STREAM=1` was
  measured as a -4.2% regression on this card (deep 81.9) and is **not** promoted; the
  two do not compose (both: 83.3). `STRATA_GDN_CHUNKED=1` is still measured only on
  gfx1151 and is not bit-identical; left off.
- **`STRATA_ARENA_PIN_GIB=40` stays** (same 96GB host). If ROCm's pinned-page handling
  starts producing `verify: timed out` (#750), the documented first step is
  `HSA_USERPTR_FOR_PAGED_MEM: 0` in the config env, not a settings rethink.
- **`whisper_cpp` runs on the CPU in this profile** (2026-12-04). The old CUDA
  `whisper_nvda` service is gone; STT is `ghcr.io/ggml-org/whisper.cpp:main` with `-t 8` on
  the Core Ultra 9 285H, so the 5070 Ti is no longer withheld from other work for whisper.
  See [Whisper STT — whisper.cpp](#whisper-stt--whispercpp-2026-12-04).
- **STT bypasses LiteLLM since 2026-12-04**: `whisper`, `lfm3-transcribe`, `gemma-4-e2b`,
  `lfm3-omni-2b` and laptop `inkling-2-mini-iq3_s` were removed from both gateway configs.
  Hermes points `stt.openai.base_url` at `http://localhost:8083/v1` directly; `whisper_cpp`
  is CPU-only and part of all three profiles. The llama-swap models remain on request.
- **First boot is a debugging session until proven on the box.** The image builds here but
  the HIP engine + Tuning + podman device wiring (`base_amdgpu`: `/dev/kfd`, `/dev/dri`,
  `ipc: host`) has never run in this repo. Check: `podman logs strata | head -50` names
  gfx1100 and the tuning table; `/v1/status` reports `vram_reserve_mib: 4096`; the desktop
  stays usable while a long prompt is read; `curl -s 127.0.0.1:8080/metrics | jq
  '.engine.arena_mib'` ≈ 33 GiB as on home.

### `server_work` migrated to the rdna3 fork image (2026-11-09)

Image: `ghcr.io/niko1221/strata:0.2.21-rocm-gfx110x`, built by
`amidg/Strata-rdna3` Actions from commit `86e0bec` (engine `0.1.49.1`, variant
`rx7900`, archs gfx1100/1101/1102, hipBLASLt + GPU/CPU vision readers). No signed
update feed: updates are a CI rebuild + image pull + `podman restart litellm_server`
after the recreate. Pinned dated tag, never `latest`, in compose.

Env block added on top of the Swift IQ2_XS baseline (quant-agnostic fork switches):
`STRATA_HIP_WMMA=1 STRATA_SELECT_WMMA=1 STRATA_RDNA_MMVQ_WAVE=3 STRATA_GR_RDNA=1
STRATA_GR_RDNA_Q8=1 STRATA_RDNA_Q6K=1 STRATA_GR_RDNA_A8=1 STRATA_QFUSE=1
STRATA_COMBINE_CPU=1 STRATA_VERIFY_QDEDUP=1 STRATA_WAIT_FUSE=1 STRATA_ROUTE_PUBLISH=1
STRATA_TOPK_SPLIT_MIN=98304 STRATA_QSA_ROWS=1 STRATA_ENGINE_NICE=0`. The fork's
`STRATA_GDN_*` / `STRATA_PREFILL_*` / `STRATA_PF_*` / `STRATA_PA_*` switches are
deliberately left off — they are tuned for the fork's IQ3_S config, not Swift IQ2_XS.
`STRATA_SET` keeps `vram-reserve-mib=4096 conversation-cache-mib=0 ple-io=direct
STRATA_SCORES_THREAD=1`; the reserve is load-bearing for the display-driving card.

Measured gate, same session, `llmbench.py --tests all --rounds 3` vs the incumbent
(2026-11-05, engine 0.1.55). Three waves of fork env switches were applied on top of
the image swap; Wave 2 (GDN) was reverted (deep -5%, acceptance -14 pts):

| | incumbent | Wave 0 (image swap) | Wave 1 (+prompt proj. + fused-IQ) | Wave 3 (+pipeline/GR/rings) |
|---|---|---|---|---|
| prefill | 1086 t/s | 1144 (+5%) | 1361 (+19%) | **1880 (+38%)** |
| deep | 94.9 t/s | 106.1 (+12%) | 107.7 (flat) | 107.8 (flat) |
| acc s/d | 53%/81% | 53%/69% | 54%/78% | 54%/73% |
| tools | 4/4 | 4/4 | 4/4 | 4/4 |
| quality | 4/4 | 4/4 | 4/4 | 4/4 |
| longctx | found, 120K | found @ 1348 t/s | found @ 1666 t/s | found @ 2158 t/s |
| vision (real 1280px) | — | reads `STRATA` | reads `STRATA` | reads `STRATA` |
| approval | PASS | PASS | PASS | PASS |

Wave 1 added `STRATA_PF_GEMM`, `STRATA_PA_FAST`, `STRATA_HC_UPMIX`, `STRATA_PF_PAD`,
`STRATA_PF_HCDOWN`, `STRATA_PF_FUSED`, `STRATA_PF_F16=2`. Wave 2 added
`STRATA_GDN_HEAD/PP/CONVL2/NOY` and was reverted (deep -5.1%, acc 51%/64%). Wave 3
added `STRATA_ADAPT_OVERLAP`, `STRATA_HEAD_MIX_MULTI`, `STRATA_FUSE_CONVAB`,
`STRATA_GR_INJ_UP`, `STRATA_GR_FUSED`, `STRATA_PREFILL_AUTO_MAX=32768`,
`STRATA_PREFILL_RING=192`, `STRATA_STAGER_RING=64`, `STRATA_KV_HOST_DMA`.
`/metrics` final: `arena_mib` 33812, `expert_cache_mib` 15416, `vram_free_mib` 4000,
`prefill_cap` 28416, `kv` k8v4. Net: **prefill +63% (1144→1880), longctx +60%
(1348→2158), deep flat, tools/quality/vision all green.**

`/metrics`: `arena_mib` 33812, `expert_cache_mib` 15416 (+408 over the no-env baseline),
`vram_free_mib` 4004 (reserve honored), `kv` k8v4, `kv_resident` 32768, `spec` 6,
`mtp_max` 4. Desktop stayed usable during the 116K-token prompt read.

**Follow-up, not in this commit:** the IQ3_S arm (base family) the fork measured
(3.5K/114 t/s single-GPU prefill/decode) is a separate change — ~48 GB shards +
~50 GB pack, which needs a disk check first (~72 GB free on `/var` is not enough for
shards *and* pack). Do it as its own commit with its own gate so the engine change and
the quant change are never confounded.


### `server_work` abandoned the fork, back on upstream (2026-11-24)

The `strata_hip` service no longer pulls `amidg/Strata-rdna3`. It now pulls
`ghcr.io/niko1221/strata:0.2.21-rocm-gfx110x` (engine 0.1.67). Reason: the fork
(`amidg/Strata-rdna3`) was a 0-own-commit snapshot of `nicejunjie/Strata-rdna3`,
44 commits behind its source, with **open production-critical gfx1100 hangs**
(#22 GPU ring hang during decode, #20 `rdna_gr_fused` barrier wait, #16 ~200K
prefill watchdog), no releases and no published images. Upstream 0.2.21 absorbs the
fork's kernel work as gfx1100 architecture defaults (`gfx11_extra.hpp`: the WMMA
prompt set, fused-IQ decode via `HIP_FAST_DEC`, `QFUSE`, `HEAD_MIX_MULTI`, `PF_PAD`,
GDN set, 32768 prefill chunk ceiling), ships maintainer-tested gfx1100 images
per release, and carries the long-conv crash (#6905), Qwen accuracy (#6776) and
pinned-download fixes.

Context moved to **524288** (YaRN ×2, auto-selected past the trained 262144).
KV is still `k8v4` (5.18 GiB KV in RAM, 32K resident window in VRAM unchanged);
arena ~33.8 GiB; whole set ~39-40 GiB of 96 GB — inside the contract, pins
unchanged. Timeout on the `qwen3.8-flash-next` gateway entry went 180 → 300 s
so a full read (~243 s at measured prefill) does not spill to Go.

Env block shrinks from ~40 lines to 17: everything `gfx11_extra.hpp` defaults is
dropped, plus the fork-only unknowns. What remains set explicitly:
`STRATA_ARENA_PIN_GIB=30`, `STRATA_ADAPT_OVERLAP=1` (with `STRATA_ADAPT_LAG=1
STRATA_ADAPT_NOWAIT=0`), **`STRATA_HIPBLASLT_TABLE=on`** (packaged engines default
the table off on gfx1100 — boot log must name it; expect `-100200`, not the
fork's measured `-100401`), `STRATA_ALLOWED_HOSTS=strata`,
`STRATA_SET=ple-io=direct STRATA_SCORES_THREAD=1 vram-reserve-mib=4096
conversation-cache-mib=0`, `PARALLEL=1`, `VISION=cpu`. Two corrections made
during verification: `STRATA_PREFILL_RING` is **gfx12-only** upstream (dropped)
and `STRATA_QSA_ROWS` is **CUDA-only** (dropped).

`REINSTALL` is gone on these images (ignored with a warning); settings apply on
recreate via preset re-save. `ai/strata-hip.Dockerfile` and
`ai/strata-entrypoint-amd.sh` were deleted (superseded by the published image;
git history retains them). Full runbook, gate table and rollback:
`/var/home/dmitrii/.opencode/plan/strata-upstream-rdna3-500k.md`.

### `server_work` first live boot: backend override and served model id (2026-11-24)

Two things the dry rollout never proved, found on the first real start:

- **`STRATA_ENGINE_BACKEND=hip` is mandatory on this desktop, not optional.** 0.2.21's
  `detect_backend()` probes `nvidia-smi`, `rocminfo`, `sycl-ls`, then sysfs PCI vendors, and
  `_first_make()` prefers cuda > hip > sycl. The image ships neither `nvidia-smi` nor
  `rocminfo`, so with a 5070 Ti (`0x10de`) and a 7900 XTX (`0x1002`) both on the PCI bus it
  concludes `backend: cuda, backend_source: sysfs pci vendor`, marks the HIP engine
  `usable: false` and exits 3 before setup. The variable reports
  `backend_source: environment` and is read as the top-priority override — the removal in
  `0da2bd1` ("unused by the 0.2.x image") was wrong.
- **The served model id is `swift-1.5-iq3_s`**, derived from family name + size; there is no
  rename flag. Strata rejects `qwen3.8-flash-next` with `model_not_found` and accepts only the
  loaded id or a generic (`local-model`). `litellm-config.desktop.yaml` therefore keeps
  `model_name: qwen3.8-flash-next` for clients but sends `model: openai/swift-1.5-iq3_s`;
  the same id applies to `server_home` (same family/size), so one config serves both profiles.
- **Two compose settings are silently dropped.** `ipc: host` is not implemented by
  podman-compose 1.6.0 at all (container comes up `IpcMode=shareable` in `pod_ai`; `shm_size`
  is applied). And `base_amdgpu`'s `privileged: true` makes podman ignore the explicit
  `--device` flags (`HostConfig.Devices` is empty) — harmless, `/dev/kfd` and `/dev/dri` are
  visible through privileged, but do not read the device list as proof of pass-through.
- First boot measured: setup ~30 s, load ~40 s, `arena_mib` 33812, `expert_cache_mib` 14693,
  `vram_free_mib` 4258, `kv` k8v4, `kv_resident` 32768; the engine log names
  `AMD Radeon RX 7900 XTX (gfx1100)` and `hipBLASLt tuning enabled (26 rows, gfx1100,
  version 100200)`.

### `server_work` measured on upstream 0.2.21 (2026-11-24)

First real measurement of the migrated service (engine 0.1.67, Swift 1.5 IQ2_XS,
524288 context, YaRN ×2, `STRATA_ARENA_PIN_GIB=30`, `STRATA_HIPBLASLT_TABLE=on`
(26-row gfx1100 / hipBLASLt 100200), `vram-reserve-mib=4096`, `ple-io=direct`,
`STRATA_SCORES_THREAD=1`). `llmbench.py --tests all --rounds 3`, single model
(cache-warm rounds 2-3; only round 1 is cold prefill — see the harness caveat).

| path | prefill | decode (shallow) | **deep** | acc s/d | tools | quality | longctx | vision | approval |
|---|---|---|---|---|---|---|---|---|---|
| direct `:8080` (r3) | **1864 t/s** (1843/1876/1864) | 90.6 t/s | **99.0 t/s** (103.9/99.0/91.7) | 61%/67% | 4/4 | 4/4 | found, 197 451 tok, 2235 t/s, 88.3 s | yes (Red) | PASS |
| via `api.gusev.tech` `:4000` (r3) | **1874 t/s** (1874/1879/1864) | 89.2 t/s | **99.2 t/s** (88.5/107.5/99.2) | 56%/69% | 4/4 | 4/4 | found, 197 451 tok, 2227 t/s, 88.7 s | yes (Red) | PASS |

- **LiteLLM costs nothing measurable** (deep 99.0 vs 99.2 t/s; longctx 2235 vs 2227
  t/s; prefill 1864 vs 1874) — same conclusion as the 2026-10-18 CUDA run.
- **500K probe:** needle **found in 514 428 tokens**, prefill **1934.1 t/s**, read
  **266.0 s**, no crash, no `verify: timed out`, desktop stayed responsive. The
  window is real and usable; a full read takes ~4.5 min (inside the 300 s timeout
  only barely — 266 s — so a cold desktop + a 500K prompt is the worst case).
- **Resources:** `arena_mib` 33 812, `expert_cache_mib` 14 693, `expert_slots` 10 709,
  `kv` k8v4, `kv_resident` 32 768, `vram` 21 572/24 560 MiB (≈2 988 free, the
  4096 reserve honored at best-effort runtime), RAM 53.6/94.0 GiB, `engine` 0.1.67.
- **vs the rdna3 fork (Wave 3, 2026-11-09, 262K context):** prefill essentially tied
  (−0.8% direct, −0.3% gateway), longctx **+3.2%** (2235 vs 2158 t/s), tools/quality
  4/4, vision and approval unchanged, accept shallow +2…+7 pts / deep −4…−6 pts.
  **Deep decode is the one regression: 99.0 vs 107.8 t/s (−8.2%).** Two confounders
  are documented, not hand-waved: (1) context is now **512K vs 262K** (2× KV in RAM —
  a real cost of the bigger window, not an engine regression), and (2) single-model
  runs drift with thermals (deep went 103.9 → 99.0 → 91.7 across the three rounds).
  An apples-to-apples 256K comparison would need an engine reinstall and was not run.
- **Gate decision: accepted.** Deep is 3 pts below the plan's −5% threshold (99.0 vs
  102), but prefill/longctx/tools/quality/vision/approval all pass and 500K is
  verified, so the migration is promoted on the strength of the long-context path (where
  agent turns actually spend time) plus the maintained, image-published, gfx1100-tested
  engine. The deep gap is recorded, not hidden. If it bites, the A/B order is
  `STRATA_GFX11_WMMA_DEFAULTS=0` → `STRATA_GFX11_DEFAULTS=0` → drop the ADAPT_OVERLAP
  trio, one variable per run; do **not** rebuild the fork.
- **Reporting quirk (not a bug):** the desktop gateway advertises
  `max_input_tokens: 491520` (= 524288 − 32768 output cap) because LiteLLM derives the
  input budget from strata's upstream `max_context` minus the declared output cap, while
  the laptop gateway reports the declared 524288 (no upstream derivation). Both are ~500K;
  the laptop config was aligned to 491520 (`fix A`) so both gateways now report 491520.
  Hermes on this machine uses the laptop gateway → 491520 in both profiles' caches.

### CUDA home (5070 Ti 16GB + 96GB RAM) notes (2026-11-24)

Pin restored to the documented contract **40** (was 36 in compose, 40 in the table).
Context now 524288 (YaRN x2) on both profiles; KV is RAM, so the 5.18 GiB KV sits on
top of the ~33.8 GiB arena — ~39 GiB of 96 GB, fine.

What setup auto-decides here (do not set by hand; check the boot log):
- **resident experts**: `--resident-experts` vs `--mmap-experts` from the RAM
  budget rule (`resident_budget_gib`); expect "loads ... into RAM" on this box.
- **PLE auto-RAM**: `STRATA_PLE_AUTO_RAM` default on where RAM fits -> table in
  RAM (+22.5% prefill measured on R9700 IQ3_S); IQ2_XS needs ~90.8 GiB
  (model 48 + table 26.8 + 16), borderline on 96 GB — the log says which.
- **ADAPT_FETCH=2**: default on cc 12.x with <=16 GiB (RTX 5070 Ti is sm_120
  16 GiB) -> +10% decode measured on RTX PRO 5000 IQ3_S, unless resident RAM
  mode disables it (log says so).
- **pcie-frac**: auto-probe default.
- **conversation-cache-mib=0** (deliberate): single-user daily driver; parking
  conversations costs RAM and the gate has no multi-turn arm yet.

Manual A/B candidates, one at a time, after the gate:
- `STRATA_ADAPT_OVERLAP=1` (+4 to +8% on A4000/P100, but -2.6% on a 5070 under
  Windows) — conflicts with ADAPT_FETCH/ADAPT_ASYNC; pick one family.
- `STRATA_ADAPT_ASYNC=1` (+7 to +11% on RTX 3090 + Ryzen 5600X) — same conflict.
- `--conversation-cache-mib 8192 --conversation-cache-slots 8` for agentic
  sessions (costs ~8 GiB RAM; helps controller/worker turn reuse).
- `STRATA_PIN_BY_NEED=1` is Windows-only; not applicable on Linux.
- 0.2.21 CUDA note: AVX-512 path is used on the 10980XE automatically.
- AVX-512 flags on the 10980XE (Cascade Lake-X: AVX-512 F/DQ/BW/VL + VNNI, no VBMI):
  - `STRATA_VNNI_TIER=1` — enables 512-bit VNNI Q2_0, supported i-quant and Q5_0 rows
    and the activation quantizer. The 10980XE matches the "F/DQ/BW/VL + VNNI, without
    VBMI" gate exactly. **Off by default and bit-changing** (rounds differently from
    the AVX-2 rows); "no speed gain is assumed." Candidate for an A/B, not a default
    (gate on quality; Swift IQ2_XS is an i-quant so the supported i-quant rows apply).
  - `STRATA_NO_KQ512=1` (default ON) — 512-bit VNNI Q4_K gate/up + Q5_1/Q8_0 down
    rows, but only for Unsloth UD-Q4_K_XL packs. Not our quant (Swift IQ2_XS).
  - `STRATA_CPU_IQ_ALL_EXACT1=1` / `STRATA_Q2_BITPLANE=1` — AVX2-without-AVX-512
    paths; not applicable (we have AVX-512).
  - `STRATA_IQ_MT_MIN=1` / `STRATA_IQ3S_MT1=1` — reproducibility switches (IQ3_S
    multi-token kernel on Alder Lake+ without AVX-512); not our quant/CPU.
  - `STRATA_FORCE_AVX2=1`, `STRATA_FORCE_ISA=...`, `STRATA_NO_AVXVNNI=1` — diagnostics
    only.
  - `STRATA_NO_KQ512=0` is the way to turn the VNNI Q4_K path off if a UD pack is
    ever tested.


### Qwen3.8-27B on 7900 XTX 24GB — retired 2026-10-17

*(Superseded by [Strata on the desktop](#strata-on-the-desktop--promoted-2026-10-17). The
tuning numbers below are kept so the dense-27B path is not re-evaluated from scratch.)*

MTP 128K, Vulkan backend on AMD RDNA3. Quant: IQ4_XS. KV quant: `q5_0`/`q4_1`. Harness
uses `chat_template_kwargs: {"reasoning_effort": "low"}`. Reasoning efforts can be set per
request and should be embedded into the agentic harnesses. Available levels are:
- xhigh (default): for complex tasks demanding thorough analysis
- medium: balancing accuracy and speed
- low: efficient reasoning optimizing for speed and cost
- none

**Decision: one llama-swap entry, effort chosen per request (2026-08-24).** Supersedes the
three-sibling layout (`qwen3.8-27b` / `-xhigh` / `-low`, 2026-08-18), which existed only
because per-request `reasoning_effort` was being dropped by the gateway. It wasn't a
LiteLLM limitation — it was a missing `allowed_openai_params` (see [LiteLLM](#litellm)).
With the param flowing, three identical instances buy nothing and cost a lot: one 24GB card
cannot co-locate two ~16GB instances, so **every effort switch was a full cold load**. Now
it is a request field.

`--chat-template-kwargs '{"reasoning_effort":"medium"}'` **stays** on the single entry — it
is the Unsloth-documented way to set Qwen3.8's effort and is the correct *default* for
clients that send nothing (Open WebUI). llama.cpp resolves effort in a fixed order
(`tools/server/server-common.cpp`): server `--chat-template-kwargs` → request
`chat_template_kwargs` → **request top-level `reasoning_effort`, applied last and winning
over both**. So the baked default and per-request override are complementary, not rivals.

Two consequences worth knowing:
- **`reasoning_effort: "none"` sets `enable_thinking = false`** outright and erases the
  kwarg — a genuine per-request off switch, and specifically *not* the
  `--reasoning-budget 0` failure mode documented below.
- **Stay inside `xhigh | medium | low | none`.** llama.cpp's CLI also accepts
  `minimal`/`high`/`max`, but Qwen3.8's template defines only the three levels; anything
  else is off-vocabulary. Hermes' ladder (`VALID_REASONING_EFFORTS`) is wider than this —
  don't use the extra levels here.

The old `groups: swap: false` pin stays removed (pinned members are never evicted, which
would have made a second instance unloadable). The entry remains `ttl: 0`.

**Measured through both LiteLLM hops (2026-08-24, n=3 per level, one hard reasoning
prompt, `max_tokens=4096`).** Model runs at `--temp 1.0`, so single samples are noise —
these are means:

| effort | reasoning chars | completion tokens |
|---|---|---|
| `none` | **0** | answers directly in `content` |
| `low` | 1535 | 860 |
| `medium` | 1615 | 1165 |
| `xhigh` | **12226** | 3551 (2 of 3 hit the 4096 cap) |

**The ladder is not linear — it is flat-ish then a cliff.** `low`→`medium` is ~5%
reasoning; `medium`→`xhigh` is ~7.6x. Budget for `xhigh` accordingly: it will hit a
4096-token cap on a hard prompt. On an *easy* prompt all three of `low`/`medium`/`xhigh`
collapse to ~310-380 reasoning chars — effort is a ceiling, not a floor, so do not
benchmark it on trivial questions (an earlier run did exactly that and looked like the
param was being ignored).

`chat_template_kwargs: {"reasoning_effort": ...}` measures the same as the top-level field
(`low`: 1680 vs 1535 chars, within noise) — both land on the same template variable, as the
precedence code above implies. Prefer the top-level field: Hermes can only send that one.

A `qwen3.6-35b` (MTP + vision, **no `--n-cpu-moe`**) entry joined this same box on
2026-08-18. One ~16GB Qwen3.8 plus a 22.66GB MoE still exceeds one 24GB card, so at most
one model is resident and a **cross-model** switch costs a full cold load — that cost is
unavoidable and is exactly what collapsing the effort siblings removed from the
*within*-model case. It shipped at `--n-cpu-moe 15`, then 5 — see the section below for
why both were wrong.

| model | prefill | decode | deep | acc s/d | tools | quality |
|---|---|---|---|---|---|---|
| **qwen3.8-27b** (q5_0/q4_1, ub2048) | **743 t/s** | **52.0 t/s** | **63.9 t/s** | 51%/82% | 4/4 | 4/4 |
| qwen3.8-27b (q5_0/q4_1, ub1024) | 731 t/s | 52.2 t/s | 62.8 t/s | 52%/80% | 4/4 | 4/4 |
| qwen3.8-27b (q4_0/q4_0, ub1024) | 735 t/s | 52.3 t/s | 60.4 t/s | 51%/73% | 4/4 | 4/4 |
| qwen3.8-27b (q4_0/q4_0, ub512) | 721 t/s | 51.0 t/s | 61.4 t/s | 48%/76% | 4/4 | 4/4 |

**Decision: q5_0/q4_1 KV at ubatch 2048 as default.** Highest deep decode (63.9 t/s),
highest acceptance at depth (82%), identical correctness to all variants. Longctx 50K at
526 t/s / 95.1s (within noise of q4/q4).

**Decision: Vulkan backend for AMD RDNA3.** Benchmarked ROCm vs Vulkan on identical
hardware (7900 XTX). ROCm wins prefill by ~16% (856 → 735 t/s) and longctx by ~12%, but
Vulkan beats ROCm on deep decode (63.9 vs 61.7 t/s at ub512, 60.4 at ub1024), on
acceptance at depth (82% vs 76-78%), and avoids the GTT fallback that killed `q8_0`/`q8_0`
and `q4-ub2048` on ROCm. Deep decode is what an agent turn does — Vulkan is the right
choice. ROCm ub512 remains the best ROCm config (no GTT fallback, stable) but Vulkan wins
on the metric that matters for agentic workloads.

**Decision: q8_0/q8_0 KV rejected.** Best deep at 65.8 t/s, highest acceptance at 86%,
but prefill collapses to 23 t/s on rounds 2-3 (model reload between rounds). Likely a
llama-server bug with q8_0 cache persistence across restarts. All correctness passes
but the instability disqualifies it.

**Thinking:** ON (368-482 reasoning chars). Approval FAIL at max_tokens=16 — reasoning
consumes the budget. Harness workaround: `chat_template_kwargs: {"reasoning_effort": "low"}`
reduces reasoning to ~83 chars for tool/quality tests.

**Qwen 3.8 27B Settings**: Use the following link: https://unsloth.ai/docs/models/qwen3.8#qwen3.8-27b-settings. By default use thinking mode settings

**Harness fixes (2026-08-15):** `parallel.py` read `completion_tokens` from `timings` but
llama.cpp puts it in `usage`. Fixed `timings()` to merge `usage` fields. Replaced
anti-thinking system messages with `chat_template_kwargs` for `reasoning_effort: "low"`.

Host ports: **8081 primary GPU (llama-swap), 8082 secondary (Arc iGPU),
8080 strata-poly** on the laptop; **8083 whisper.cpp STT (CPU)** on both machines; the
desktop's **Strata is on 8080** (no Open WebUI
anywhere since 2026-10-17). Both machines run their gateway on 4000, and both run their
resident Strata container as `strata` on 8080 — they are separate hosts, so neither the
port, the name, nor the `/var/mnt/data/llama/strata` path conflicts.

Container-internal ports are always 8080, which is why `litellm-config.*.yaml` points at
`http://llama_swap_*:8080/v1` (laptop llama-swap) or `http://strata:8080/v1` (both
machines' resident engine) regardless of the host mapping. Changing a host port does not
require a LiteLLM change.

**The laptop runs nvidia + intel concurrently.** They used to share a container name and
port via the `base_llama_swap` anchor, which made them mutually exclusive. `container_name`,
`ports` and the config mount are per-service now — do not move them back into the anchor.

Request flow: agents → LiteLLM (`:4000`) → llama-swap (`:8081`/`:8082`) → a `llama-server`
subprocess per model, **on the laptop only**; and agents → LiteLLM → strata-poly
(`:8080`) → one long-resident process, also on the laptop. The desktop's flow is agents →
LiteLLM → Strata (`:8080`) → one long-resident process (no per-model spawn, no TTL). GGUFs live in
`${LLAMA_MODELS_DIR:-~/.llama/models}`, mounted at `/models` (this laptop:
`/mnt/data/llama/models`).

### Qwen3.6-35B-A3B on 7900 XTX 24GB — retired 2026-10-17

*(Superseded by [Strata on the desktop](#strata-on-the-desktop--promoted-2026-10-17); the
`--n-cpu-moe` findings below still explain why desktop llama.cpp tuning never transferred.)*

**Decision: no `--n-cpu-moe` at all, `--ubatch-size 1024`, and the Qwen3.6 thinking-mode
*precise-coding* sampler — `--temp 0.6`, no presence penalty.** `53.0 → 177.6 t/s deep, a
3.35x gain`. Three changes, and **only two of them were performance fixes**: dropping
`--n-cpu-moe` (2.84x) and dropping `--presence-penalty 1.5` (1.18x). The temperature move
`1.0 → 0.6` is a **quality** decision for this box's coding workload and costs nothing
measurable — do not cite it as a speed change.

| config | prefill | shallow | **deep** | acc s/d |
|---|---|---|---|---|
| as-shipped (`-ncmoe 5`, ub2048, `-presence-penalty 1.5`) | 2265 t/s | 43.4 | **53.0** | 57%/75% |
| `-ncmoe 5`, ub1024 | 1989 t/s | 44.2 | **54.1** | 53%/76% |
| `-ncmoe 3`, ub1024 | 2177 t/s | 59.6 | **66.7** | 59%/75% |
| `-ncmoe 1`, ub1024 | 2488 t/s | 82.1 | **89.4** | 53%/72% |
| **no `-ncmoe`**, ub1024 | 2094 t/s | 142.7 | **150.4** | 60%/73% |
| **promoted: no `-ncmoe`, ub1024, `--temp 0.6`, no penalties** | **2115 t/s** | **163.2** | **177.6** | **63%/80%** |

**`--n-cpu-moe` is catastrophic on this box, and the laptop's rule inverts.** The laptop
tier buys VRAM headroom with N because there N is nearly free; here **every single expert
layer left on the CPU costs ~2.4-4.5 ms per token**, against a 6.65 ms total token budget
when all 40 are on the card. One layer costs ~40%. Even `N=1` gives up 41% of decode.

The cost is **per layer, not per byte** — `--ubatch-size 2048 → 1024` at fixed `N=5`
changed nothing (53.0 → 54.1), so this is not the compute buffer and not bandwidth. It is
the GPU→CPU→GPU round trip that every CPU-resident expert layer forces on every token,
multiplied by MTP verifying 2-3 tokens per step. Diagnosis before the sweep: **3.33 GiB of
VRAM sat free while 2.14 GiB of experts sat in GTT** (`mem_info_gtt_used`) — the card had
room for all of them and was not being given them.

**Why the laptop's tuning does not transfer.** The desktop is a Ryzen 7 5800X on
dual-channel DDR4 (~45-50 GB/s); the laptop is LPDDR5x at roughly twice that. A
CPU-resident expert layer is therefore ~2x more expensive here — and the card is 24GB, so
unlike the 8GB laptop it never had to pay. `--n-cpu-moe` on this box is a pure loss with
no compensating benefit. **Do not copy N between tiers.**

**`--presence-penalty 1.5` costs 15% of deep decode. Temperature is free.** The shipped
entry carried the *instruct* row's presence penalty inside an otherwise *thinking*-row
sampler. Isolated at `N=0`/ub1024, one axis at a time:

| sampler | deep | accept s/d |
|---|---|---|
| `--temp 1.0 --presence-penalty 1.5` (as shipped) | 150.4 | 57%/**73%** |
| `--temp 1.0 --presence-penalty 0.0` | 177.7 | 61%/**80%** |
| `--temp 0.7 --presence-penalty 0.0` | 177.6 | 63%/80% |
| **`--temp 0.6 --presence-penalty 0.0`** (promoted) | **177.6** | 63%/**80%** |

**The whole gain is the penalty; temperature does nothing at all** — 177.6/177.7/177.6 and
a flat 80% acceptance across 1.0, 0.7 and 0.6. The mechanism is specific to speculative
decoding: a presence penalty is a context-dependent, position-varying shift on logits the
MTP draft head does not model, so its proposals get rejected (**80% → 73%**). Temperature
scales logits monotonically and leaves the verification ordering intact. An earlier
revision of this section blamed temperature as well — that was wrong, and it was wrong
because the first sweep moved temperature and the penalty together.

**Consequence: on an MTP config a penalty is a speed setting; temperature is not.** Pick
temperature on quality grounds alone, and note that `llmbench` cannot help — `t_quality`
and `t_longctx` pass `temperature=0` explicitly (`llmbench.py:347,365`), overriding the
server sampler, so this harness measures the sampler's effect on speed and acceptance and
**never on quality**.

**The Unsloth Qwen3.6 recommendation** (https://unsloth.ai/docs/models/qwen3.6) is the
authority, and neither the shipped config nor the first promoted attempt matched it:

| mode | temp | top_p | top_k | min_p | presence | repeat |
|---|---|---|---|---|---|---|
| thinking, general | 1.0 | 0.95 | 20 | 0.0 | **0.0** | 1.0 |
| **thinking, precise coding (promoted)** | **0.6** | 0.95 | 20 | 0.0 | **0.0** | 1.0 |
| instruct (non-thinking) | 0.7 | **0.8** | 20 | 0.0 | **1.5** | 1.0 |

**The rows are not mix-and-match** — that splice is exactly what cost 15%. A first attempt
promoted `--temp 0.7 --top-p 0.95`, which matches neither row (0.7 is the instruct
temperature, 0.95 the thinking top_p); it came from `llama-swap-nvidia.yaml`, not from any
Qwen3.6 source. `--presence-penalty 0.0 --repeat-penalty 1.0` are written explicitly even
though they are llama.cpp defaults: in a comment-free config that is the only record that
their absence is deliberate.

**The precise-coding row is the promoted default** because this box serves coding agents,
and the choice is free: 0.6, 0.7 and 1.0 all measure 177.6-177.7 deep at 80% acceptance.
Moving to the general row is a **temperature-only edit** with no throughput consequence, so
decide it on output quality, not on this table. Note that `llmbench` cannot settle that
either — see the `temperature=0` caveat above.

**The penalty finding is corroborated independently in this file.** The tiny tier already
records *"`presence_penalty` 1.5-2.0 (Unsloth's recommendation) destabilises short factual
output"* — a 2B answered "17 times 4" as 56 at pp 1.5, and 68 at pp 0. That was a
correctness observation on a different tier; this is the same parameter costing **15% of
throughput and 7 points of draft acceptance** on an MTP config. `presence_penalty 1.5`
has now hurt this stack twice, on two axes, on two tiers.

**Unchecked, same shape:** all three `qwen3.8-27b` entries carry `--temp 1.0 ...
--presence-penalty 1.5`. If the Qwen3.8 page splits thinking/instruct the same way, they
have the same splice and the same ~15% on the table. Not verified — that is a different
model with a different page, and it needs its own sweep before anyone touches it.

**Rejected, measured:** `--threads 8` (150.8 vs 150.7 — with no CPU expert work, threads
are irrelevant on this tier; the laptop's thread sweep does not apply either) and
`q8_0/q8_0` KV (150.2, acceptance 72% — buys nothing and costs VRAM; KV is already cheap
on this hybrid).

**MTP still earns its place, but for a different reason than on the laptop.** Control with
`--spec-type` removed: **113.5 deep vs 150.7, a 1.33x gain** — squarely in the 1.17-1.40x
band the community reports for a *fully GPU-resident* A3B, versus 1.53x when the experts
were CPU-bound. The prefill trade the upstream PR predicted also finally appears here:
**MTP now costs 28% of prefill** (2890 t/s without it, 2080 with), because the baseline is
no longer gated by the CPU expert gather. Both numbers move exactly as *Why the published MoE numbers
understate this machine badly* predicts — that section describes the laptop's regime, and
this box is now in the other one.

**Gate** (run on the exact promoted flag set, alternating against `qwen3.8-27b`):
`tools` 4/4, `quality` 3/4 (identical to the incumbent — the known `terse_title` budget
case), `vision` yes. Vision was additionally checked with a **real 1280x1280 image**,
not just `llmbench`'s 1x1 PNG: 1623 prompt tokens, reads the word, `finish: stop`. The 1x1
PNG proves the projector loads and almost nothing about the encoder's compute buffer — at
`N=0` this config has less headroom than the one the vision floor was measured on.

**Not yet measured:** `--load-mode none` was promoted on the laptop because *experts were
CPU-resident* and mmap indirection sat on the expert-gather path. No expert is CPU-resident
here, so that rationale no longer applies and plain mmap may cost nothing while making
llama-swap's cold loads cheaper. Untested — do not assume either way.

## Strata-poly on the laptop — REMOVED 2026-12-03 (historical; Inkling 2 Mini era, Tiel retired 2026-11-30)

**PolyStrata is gone from this repo.** The `ai/PolyStrata` submodule and
`ai/polystrata.Dockerfile` are deleted (git history retains them). The laptop's
`strata_laptop` service was repointed on 2026-12-04 to Qwen4-35B-A3B UD-IQ4_XS
(see the table above); the Inkling 2 Mini settings shown below are historical
and no longer active.
Everything below is the strata-poly record: **do not re-add the submodule or rebuild
the Dockerfile**, and poly-era specifics — the `strata-poly` unload endpoint, poly env
vars, the borrowed-name trick — do not carry over to the upstream image.

The laptop's `strata_laptop` compose service runs the container **`strata`** (submodule
`ai/PolyStrata`, pinned to **`v0.2.20-poly.7`** = `0d73bb29`; image
`localhost/strata-poly:0.2.20-poly.7`), now serving **Inkling 2 Mini UD-Q4_K_XL** with
`FAMILY=inkling MODEL=UD-Q4_K_XL CONTEXT=524288 VISION=cpu GGUF_DIR=/models/inkling
DRAFTING=auto PARALLEL=1` on the RTX 5070 8GB. The engine is reachable directly on `:8080`;
LiteLLM's old `tiel-coder-35b` entry was removed 2026-10-26. The Tiel-era plan/runbook was
`ai/plans/strata-laptop-tiel.md` — removed 2026-12-04, git history retains it.

**v0.2.20 layout and image build (2026-11-30).** PolyStrata's source moved: `setup.py` is
`terminal/setup.py`, the engine source is `engine/`, and the container is "Terminal + an
engine component package" built by `tools/docker/Dockerfile` + `tools/docker/build.sh`. The
old `ai/polystrata.Dockerfile` (root `setup.py`, `engine-poly/`) no longer applies and is
unused. There is no published PolyStrata container image; `strata-poly` is not in the
published `ghcr.io/niko1221/strata` images. The laptop image is built locally, without
compiling:
  1. release asset `strata-poly-linux-x64-cuda13-64b69cab7e073972.tar.gz` (v0.2.20-poly.7,
     engine 0.1.66, archs 75/80/86/89/120) → `package_engine.py` (needs the CUDA 13
     `libcudart/libcublas/libcublasLt` added to the src; the release does not ship them) →
     engine component `0.1.66-linux-x86_64-cuda-cuda13`;
  2. `tools/docker/build.sh --ctx-only` assembles the context (Terminal sources + engine);
  3. `podman build` with `tools/docker/Dockerfile` → `localhost/strata-poly:0.2.20-poly.7`.
The Terminal is 0.2.20 (build 0.1.66); `strata --version` confirms it.

**CyberTiel MTP-UD-IQ4_XS wiring (2026-11-30, not yet tested).** The laptop's weights are
`Cyber-Tiel-Coder-35B-A3B-MTP-UD-IQ4_XS.gguf` (18.12 GB, from
`peculiar-ragdoll/Cyber-Tiel-Coder-35B-A3B-GGUF-MTP`) — the MTP-embedded variant of the
same abliterated Ornith 1.5 (`qwen35moe`, 40 blocks: 30 SSM/DeltaNet, 10 full attention,
256 experts / 8 active, native context 262,144). The draft block is **inside** the file,
so PolyStrata's tiel path (`"draft": "own"`) uses it and the service sets
`DRAFTING=auto`. The old non-MTP `Cyber-Tiel-Coder-35B-A3B-UD-IQ4_XS.gguf`, the separate
`mtp-Cyber-Tiel-Coder-35B-A3B.gguf`, and the duplicate `cybertiel-35b-mmproj-bf16.gguf`
were deleted; so were the old Tiel `Tiel-Coder-35B-A3B-MTP-UD-Q3_K_XL.gguf` and its
`tiel-coder-35b-mmproj-BF16.gguf` hardlink (the canonical `mmproj-BF16.gguf` remains,
and `mmproj-F16.gguf` stays for the gemma entries).
  - `Tiel-Coder-35B-A3B-MTP-UD-Q4_K_XL.gguf` is a **symlink** to the MTP-embedded file;
    the borrowed UD-Q4_K_XL slot gives `gguf_dir_shards` the published name to find, and
    `verify_poly_own` accepts it as an own qwen35moe GGUF (the size differs from the
    pinned UD-Q4_K_XL, so setup's RAM/VRAM estimates are the pinned file's — 27 GB RAM /
    20 GB arena beside an 8 GB card).
  - `mmproj-BF16.gguf` (902,822,016 B, sha `d9ce3102…`) is the tiel projector. `VISION=cpu`.
  - `llama-swap-nvidia.yaml`'s `tiel-coder-35b` entry was repointed to the same file and
    `mmproj-BF16.gguf`; it runs `--spec-type draft-mtp`, which the embedded block supports.
  - Context: 262,144 is native. 500K is **not** native — it needs YaRN (setup's
    `--context >262144` picks yarn and derives the factor); treat the 500K tier as
    experimental and measure it, do not assume it.

**The name is the desktop's name on purpose.** The desktop's resident container is also
`strata`, and the data dir on both machines is `/var/mnt/data/llama/strata` — same name,
same path, separate hosts, two different engines. The laptop's compose **service key** is
`strata_laptop` only because the shared `compose.yml` cannot hold two services with the
same name: `podman-compose` commands take the key, `podman` commands and the podman DNS
name take `strata`. `STRATA_ALLOWED_HOSTS=strata` matches the desktop's precedent.

**Two engines, and the difference is not cosmetic.** `ai/Strata` (Niko1221/Strata) serves
the `qwen4exp` architecture only — it cannot run Tiel at all. Tiel is `qwen35moe` (the
Qwen3.6-35B shape: 40 layers, 256 experts, 8 to a token) and runs on PolyStrata's
**`strata-poly`** engine, which reads the GGUF **in place** with a VRAM expert cache and a
system-RAM working set. The desktop `strata` container is untouched by this addition, and
the two engines share nothing at runtime: different repos, different binaries, different
configs. **Do not copy env settings between the two `strata` containers** — the two images
take different variables, and the same name means nothing to the other image.

**The old Dockerfile gap (historical, pre-0.2.20).** Before v0.2.20, PolyStrata's own
`Dockerfile` built only the Qwen `strata` engine; `ai/polystrata.Dockerfile` added the
missing `strata-poly` build. v0.2.20 replaced that with the Terminal + engine-component
layout described above; `ai/polystrata.Dockerfile` was deleted 2026-12-03 along with the
submodule (git history retains it).

**The name deliberately does not match the engine's registry name.** `tiel-coder-35b`
names the **strata-poly** weights now, exactly as `qwen3.8-flash-next` names Swift
weights on the desktop. The engine advertises `tiel-coder-35b-a3b-ud-q3_k_xl`
(`fam["name"]` + quant) on `/v1/models`, and PolyStrata's server answers any requested
model name (`model_for` in `serve/server.py` — *"Other names are still served, as
before"*), which is why the LiteLLM `model:` field stays `openai/tiel-coder-35b` and no
client pin changes. Do not rename the gateway, and do not treat the advertised id as a
rename prompt.

**The draft block ships inside the GGUF.** Tiel/Ornith's draft block is inside the main
file (`"draft": "own"` in setup's family table). The MTP-embedded CyberTiel
(`...-MTP-UD-IQ4_XS.gguf`) is the file poly runs; the separate `mtp-*.gguf` head was
deleted 2026-11-30. Do not add a separate `--draft-model` for this model.

**Memory contract: ~21 GB working set, no arena pin.** setup.py's own family entry for
UD-Q3_K_XL says `ram_gb: 21`, `vram_beside_gb: 4.7` on an 8GB card, and the reference
laptop measured 21.8 GiB in use on 32GB. There is **no `STRATA_ARENA_PIN_GIB`** for poly
and none should be invented: poly has no packed arena. `ulimits.memlock: -1` is still
mandatory — poly pins its RAM the same way as the desktop engine, with
`cudaHostRegister`, so `grep VmLck` reads 0 and means nothing; read the engine's
`/metrics` instead (same lesson as the desktop).

**Co-residency is the standing failure mode, and the unload-first rule is not optional.**
While strata-poly is resident it holds ~7-8GB of the 8GB card. **Any** llama-swap load on
`:8081` — `gemma-4-26b-a4b`, `gemma-4-e4b`, or the llama.cpp `tiel-coder-35b` fallback —
must be preceded by `curl -s -X POST -H 'Content-Type: application/json' -d '{}' 127.0.0.1:8080/api/models/unload`; llama-swap has no
way to call that endpoint, so it is a human (or harness) step. The reverse is symmetric:
unload `:8081` before a request to `:8080`. There is **no LiteLLM `fallbacks:` block**
between the two backends, deliberately: the repo rejected fallbacks for this card because
every escalation is a full reload, and the fallback path would thrash every turn of a
long session. Switchover is a runbook step, not routing.

**Weights, names, and the model id.** `Tiel-Coder-35B-A3B-MTP-UD-Q3_K_XL.gguf` (17.2GB)
and `mmproj-BF16.gguf` (0.9GB) — **original repo filenames**; setup.py matches them
exactly. The laptop's copy of the projector is named `tiel-coder-35b-mmproj-BF16.gguf`
(the llama.cpp entry's mount name), so `mmproj-BF16.gguf` must be a **hardlink** to it
(`ln`, 0 bytes; verified `902822016` B / `d9ce3102…`). Without the link setup finds no
projector in `$LLAMA_MODELS_DIR` and downloads its own 0.9GB copy. The separate MTP head
file is unused by poly. The models dir is
mounted **writable** (`.done` markers), both mounts carry the SELinux `:z` label, and the
data dir default is `${STRATA_DATA_DIR:-/var/mnt/data/llama/strata}` — **the desktop's path
name on purpose**: the two boxes are separate hosts with separate disks, so a shared name
never aliases, and the same `$STRATA_DATA_DIR` override works on both.

**Measured, gated, and promoted (2026-10-19).** Same-session A/B, `llmbench.py --tests all
--rounds 3`, both arms on this laptop, same GGUF:

| | **strata-poly** (`:8080`) | llama.cpp (`:8081`) |
|---|---|---|
| prefill (r1) | **1704 t/s** | 1638 t/s |
| decode (shallow) | **59.7 t/s** | 26.7 t/s |
| deep | **51.2 / 63.3 / 65.1** | 32.6 / 34.5 / 33.5 |
| draft accept s/d | 60-81% / 80-92% | 44-52% / 81% |
| 50K longctx | 50,173 @ 1338 t/s (37.5 s) | 49,968 @ 1451 t/s (34.4 s) |
| tools / quality / approval | 4/4 / 4/4 / PASS | 4/4 / 4/4 / PASS |
| vision (1×1 / real 1280px) | yes / `PLATYPUSS`, 7.6 s | yes / `PLAYYUUS` |

**Deep is ~90% faster at depth (63-65 vs 33-34 t/s), prefill is a tie, long-context ingest
is ~8% slower, and correctness is identical.** Poly round 1 (51.2 deep) is a warm-up
outlier; rounds 2-3 are the steady state. Absolute values drift 20-30% with thermals — the
incumbent's 2026-10-18 baseline read 40.1 deep, today it read 33.5 in the same session in
which poly read 63-65. Vision was also checked manually on a real 1280px image, not just
the harness's 1×1 PNG. VRAM 7544 MiB at load with `vram_free_mib: 255` (the elastic expert
cache owns that margin), system RAM ~29 GB in use. First boot ~30 s (engine is prebuilt in
the image); warm reload after an unload ~4 s.

**Qwen3.6-35B-A3B UD-Q3_K_XL on the same engine (tested 2026-10-19, not installed).** The
`qwen36` family is supported by strata-poly, but its size menu is **UD-Q3_K_M / UD-Q2_K_XL /
UD-Q4_K_M** — UD-Q3_K_XL is **not** a supported size, and setup hard-fails on its pinned
size/SHA-256. The file already on disk was tested through the supported path by aliasing it
to the Q3_K_M size in a throwaway models dir (`.done` marker; the engine reads the real
tensors, and the Q3_K_M budget numbers are effectively identical to Tiel's). Same card,
same session, same suite: **prefill 1682 t/s, shallow 88.2, deep 72.7 / 76.9 / 82.3 t/s**,
accept 82%/94%, 49,968-token needle @ 1375 t/s (36.3 s), tools 4/4, quality 4/4 (including
`terse_title`), approval PASS, real-1280px vision reads `PLATYPUS` in 6.1 s. That is
**~20-30% faster at depth than Tiel on the same engine** (63-65), with slightly better draft
acceptance and OCR. **UD-Q3_K_M was downloaded from the pinned revision for the coding A/B
below** (`5bc3e238`, 17.10GB, SHA-256 `8966dd0c…` verified), then **both Qwen3.6 files and
the Qwen projector were deleted on 2026-10-19** — see the cleanup note at the end of this
section.

**Coding A/B, Qwen3.6 Q3_K_M vs Tiel Q3_K_XL (2026-10-19).** Five small tasks with hidden
`unittest` suites — 2 bug fixes (`stats.py`, a CSV line parser) and 3 implementations
(`merge_intervals`, `parse_duration` with strict validation, an `LRUCache` with capacity 0
and MRU-on-update) — same 131072 context, temperature 0, up to 3 repair attempts. **Both
models passed 5/5 on the first attempt**, so this suite cannot separate their quality:

| | Tiel Q3_K_XL (17.2GB) | Qwen3.6 Q3_K_M (17.1GB) |
|---|---|---|
| pass@1 | **5/5** | **5/5** |
| wall time, all 5 | **71 s** | 338 s |
| completion tokens | **4,256** | 25,853 |
| per-task time | 3-29 s | 20-86 s |

Qwen's thinking traces alone ran 1.4-6.6k tokens on tasks Tiel answered in 185-1.8k
(294 vs 6,564 for the LRU). **Quality is a tie here; Tiel is ~4.7x faster and ~6x leaner, so
it stays the default.** The suite saturates, so it does not test deep agentic coding — Tiel's
own card claims 12/25 on SWE-bench-Live against 8/25 for stock Qwen3.6-35B-A3B, which this
harness cannot reproduce. Keep the Tiel choice on efficiency and the user's prior experience,
not on a quality win measured here.

**Qwen3.6 removed, Tiel Q3_K_XL is the only model left (2026-10-19).** The two Qwen3.6
GGUFs (Q3_K_XL 17.23GB, Q3_K_M 17.10GB), `qwen3.6-35b-mmproj-F16.gguf` (899MB) and both
throwaway test dirs were deleted: **35.24GB freed** (162.41 → 127.17GB used on
`/var/mnt/data`). No config referenced them — `llama-swap-nvidia.yaml`,
`llama-swap-intel.yaml`, `litellm-config.laptop.yaml`, `compose.yml` and
`strata/config/*.json` all came back clean. Kept: `Tiel-Coder-35B-A3B-MTP-UD-Q3_K_XL.gguf`
(17.23GB), `tiel-coder-35b-mmproj-BF16.gguf` and its `mmproj-BF16.gguf` hardlink (903MB),
`strata/config/strata-tiel-ud-q3_k_xl.json` and the tiel pack. The resident `strata`
container stayed healthy and loaded throughout (`model: tiel-coder-35b-a3b-ud-q3_k_xl`,
`loaded: true`).

**The coding arm is now in the benchmark repo.** `~/Projects/llm-benchmarking/coding.py` is
the standalone arm: five tasks, hidden `unittest` suites (stdlib only — the measurement
above used a pytest prototype), models interleaved task-by-task, `--repair-attempts`,
`--only`, `--json`, `--fail-on-failure`. Run it against strata-poly with
`./coding.py --models tiel-coder-35b-a3b-ud-q3_k_xl --endpoint http://127.0.0.1:8080/v1`.
Re-validated through `coding.py` on 2026-10-19: Tiel 5/5 pass@1, 58.0 s, 2,756 tokens
(per-task times differ from the table only by session noise).

**Known risks, accepted:** the submodule is pinned to a **tag**, not main, because
PolyStrata has active churn; podman is undocumented upstream (same CDI fallback as the
desktop); the image build runs on the machine it runs on, and the entrypoint warns on a
CPU without AVX2 (the Ultra 9 285H has AVX2 — fine). **`STRATA_ALLOWED_HOSTS` is not on
this list** — the pinned poly server reads it itself (`serve/server.py:6815`,
`allowed_hosts_of`), so the gateway hop is expected to work; the B4.4 check stays and
`API_KEY` remains the fallback. Fresh-host note: `ai/polystrata.Dockerfile` pins
`FROM docker.io/nvidia/cuda:…` because an unqualified `nvidia/cuda` makes podman's
short-name resolution fail (no TTY) before the build starts.

### Strata-poly (laptop) gotchas

- **`ulimits.memlock: -1`** — poly pins memory; the container fails at startup without it.
- **First start is minutes of silence, not a hang** — the setup pass writes the tokenizer
  pack, the expert profile and the run config before `:8080` opens. No model download
  happens: the GGUFs are bind-mounted. The healthcheck's `--start-period=600s` covers it.
- **`REINSTALL=1`** re-runs the setup pass after a settings change (context, vision, host),
  same mechanism as the desktop's `STRATA_REINSTALL`.
- **The models dir is writable, both mounts are `:z`** — same rules as the desktop service,
  same reasons.
- **`stop_grace_period: 90s`**, not the repo default 5s — releasing pinned memory on
  SIGTERM is slow on this engine family too.
- **No `KV` setting is pinned** — poly runs setup.py's default (`int8`). Step down only if
  a long prompt OOMs, and say so here with the measurement.
- **CPU is by design; `--threads` is the knob (2026-10-20).** The engine computes every
  expert not in VRAM on the CPU. `--threads N` in the config `args` sets the expert worker
  count (metrics `pool_workers`); without it, all usable cores. Same session, `perf --rounds 3`,
  deep: **16 workers 63-65 t/s (~88% CPU)**, 5 workers unpinned 53-56 (~52%), 5 workers on
  P cores 0-5 54-56 (~60%), 5 workers on E cores 6-13 45-46 (~44%), 10 workers on P + half
  E (0-10) 56-57 (~67%). **The laptop is promoted to `--threads 5`** for the CPU headroom;
  the 16-worker default is ~13% faster at depth. Rootless podman cannot use `cpuset:` here —
  the cpuset controller is not delegated to the user slice and the container fails to start
  (`controller 'cpuset' is not available under ... user.slice`). Live per-thread affinity
  works but is lost on restart; a persistent pin needs a wrapper or system-level delegation.

## Direct naming (2026-08-25)


Aliases are gone. Agents, Hermes, and opencode now reference models directly:

| resolved name | source | use |
|---|---|---|
| `qwen3.8-flash-next` | desktop (5070 Ti / 7900 XTX, Strata, 512K, vision) | main agent, delegation, vision, anything user-facing |
| `tiel-coder-35b` | laptop dGPU, **strata-poly** (container `strata`, 131K, UD-Q3_K_XL read in place, vision on CPU, ~21GB RAM) | **deprecated on the laptop 2026-10-26** — removed from `litellm-config.laptop.yaml` and from every Hermes role; the engine still serves it on `:8080` directly. When it was wired, the 2026-10-19 A/B promoted it: deep 63-65 vs llama.cpp's 33-34 t/s, tools/quality/approval equal |
| `gemma-4-26b-a4b` | ~~laptop dGPU (RTX 5070, MTP, 131K, vision, QAT UD-Q4_K_XL, N=27)~~ | **not exposed by LiteLLM since 2026-10-20**; the llama-swap entry remains for a manual `--profile nvidia_llama_cpp` start |
| `gemma-4-e4b` | ~~laptop dGPU (RTX 5070, MTP, 128K, qat, q8_0 KV, vision)~~ | **not exposed by LiteLLM since 2026-10-20**; the llama-swap entry remains for a manual `--profile nvidia_llama_cpp` start |
| `tiel-coder-35b` *(llama-swap entry, `:8081`)* | laptop dGPU llama.cpp (RTX 5070, MTP, 131K, UD-Q3_K_XL, N=35, ub2048, vision via CPU projector) | **manual fallback** since 2026-10-19, reachable direct on `:8081/v1`; **not in the `laptop` profile since 2026-10-20** (`--profile nvidia_llama_cpp`). Needs strata-poly unloaded first. Its measured baseline (deep 40.1 / prefill 1442, won the 2026-10-18 Q3_K_XL A/B) is the number the poly arm must beat |
| ~~`qwen3.6-35b`~~ (Q3_K_XL) | *deleted 2026-10-19 — lost the 2026-10-18 A/B on agentic task time and image OCR* | — |
| ~~`lfm2.5-24b`~~ | *retired 2026-10-18 — replaced by `gemma-4-26b-a4b`; GGUF deleted* | — |
| ~~`tiel-coder-35b`~~ | *retired 2026-10-18; GGUF deleted* | — |
| `gemma-4-e2b` | laptop iGPU (Arc, 32K, Q4_K_M, f16 KV, `--reasoning off`, vision via mmproj) | **on request since 2026-12-04**: entry stays in llama-swap only — removed from LiteLLM and all fallback chains that day; no Hermes role points at it; `ttl: 600` |
| `lfm3-omni-2b` | laptop iGPU (Arc, 32K, Q8_0, f16 KV, `--reasoning off`, audio+vision projector) | **on request since 2026-12-04**: entry stays in llama-swap only — removed from LiteLLM (including `lfm3-transcribe`) that day; no Hermes role points at it; `ttl: 600`; former aux roles went to `hy4-flash` (OpenCode Go) |
| `embeddinggemma-2` | laptop iGPU (Arc, 8K ctx, embeddings only) | embeddings |
| `glm-5.3-flash` | **OpenCode Go** (`https://opencode.ai/inference/go/v1`), 1M/131K declared in full | cloud fallback for `qwen3.8-flash-next` on both machines; see [OpenCode Go entries](#opencode-go-entries--cloud-fallbacks-2026-10-22) |
| `deepseek-v4.1-flash` | **OpenCode Go**, 1M/384K declared in full | second hop for `qwen3.8-flash-next` on both machines |
| `beam-free` | **OpenCode Go**, free, text-only, 1048576/131072 | added 2026-11-24 as `gemma-4-e2b`'s fallback and the `auxiliary.web_extract` target, replacing `mimo-v2.6-flash` (TokenDyno Go: 159 t/s + 0.66s TTFT vs mimo's 90 t/s + 1.7s); free model outside the Go allowance |
| `hy4-flash` | **OpenCode Go**, open weights, 1048576/65536, 0-day retention | `inext` `vision` primary (2026-11-24), fallback `→ deepseek-v4.1-flash → gemma-4-e2b`; see [OpenCode Go entries](#opencode-go-entries--cloud-fallbacks-2026-10-22) |

- **The desktop name changed 2026-10-17: `server-qwen3.8-27b` → `qwen3.8-flash-next`.**
  The old dotted name and `server-qwen3.6-35b` are gone from the desktop; the laptop config
  still lists them and is scheduled for a separate rewiring (see
  [Strata on the desktop](#strata-on-the-desktop--promoted-2026-10-17)). `~/.hermes/config.yaml`
  and `~/.config/opencode/opencode.json` must be re-pointed to `qwen3.8-flash-next` on the
  desktop side, and unset on the laptop side until its rewiring lands. The name is direct —
  no `server-` prefix, no aliases — like everything else.

- **`ornith-1.5-9b` is retired (2026-10-17).** Too weak to figure tasks out in practice; the
  fast GPU-resident slot is `gemma-4-e4b`, which is multimodal and does the same jobs better.
  Removed from `llama-swap-nvidia.yaml`, `litellm-config.laptop.yaml`, `~/.hermes/config.yaml`
  (its `skills_hub` / `approval` / `mcp` tasks → `gemma-4-e4b`) and `opencode.json`; the GGUF
  (6.5 GB) is deleted. If a fast 9B is ever wanted again, note it was the *only* thing at 64K
  on the dGPU — everything current runs 128K.

- **Two spellings of the server names existed; one is gone.** The laptop's
  `litellm-config.laptop.yaml` carried the dotted `server-qwen3.8-27b` /
  `server-qwen3.6-35b` remote entries; the desktop's `litellm-config.server.yaml` and its
  `model_group_alias` entries were deleted on 2026-10-17, and the laptop's two dead entries
  followed on **2026-10-19**. Every config in this repo now names `qwen3.8-flash-next` and
  nothing else for the desktop. Only a client-side pin can still spell the old names —
  `~/.hermes/config.yaml` on the laptop does, and that is the remaining rewiring.
- **Only one dGPU model is resident at a time (~15-30 s swap).** The RTX 5070 carries
  `tiel-coder-35b` (default, `ttl: 0`), `gemma-4-26b-a4b` (on-demand) and `gemma-4-e4b`
  (on-demand); requesting another evicts the loaded model. All run 131K/128K.
  `ttl: 0` means tiel never *idle*-unloads, but that does not exempt it from a
  cross-model swap.
- **The rule is now across engines, not just models: one resident engine on the card.**
  `strata` (strata-poly) holds ~7-8GB while resident, and llama-swap cannot unload
  it — free it first with `curl -s -X POST -H 'Content-Type: application/json' -d '{}' 127.0.0.1:8080/api/models/unload` before any
  `:8081` load, and unload `:8081` before a request to `:8080`. LiteLLM has no fallback
  path between the engines by design (see
  [Strata-poly on the laptop](#strata-poly-on-the-laptop--tiel-coder-35ba3b-2026-10-19-rollout-pending)).
- **`gemma-4-e4b` runs the QAT variant** (`gemma-4-E4B-it-qat-UD-Q4_K_XL.gguf`) with its own
  projector (`gemma-4-e4b-qat-mmproj-F16.gguf`). KV cache: `q8_0` (7432 MiB total).
  MTP head is shared with the non-QAT variant (`mtp-gemma-4-E4B-it.gguf`).
  Smaller KV cache types (q5_1) caused memory spill to system RAM and halved decode speed.
  Full benchmark pending.
- **`gemma-4-e4b` MTP head** is `mtp-gemma-4-E4B-it.gguf` (95 MB) — separate file like the
  26B, not bundled in the GGUF. `embedding_length_out` must match the target's `n_embd`.
- **`qwen3.8-flash-next` is the only vision model on the desktop tier**, carrying a
  `mmproj-Qwen3.8-Flash-Next-BF16.gguf` projector; on the laptop that role is
  `gemma-4-26b-a4b` (and `gemma-4-e4b` as the on-demand alternative). A blind model
  confidently describing an image is worse than a clean error. When deleting a vision model,
  **re-point the fallback in the same change**.
- **`embeddinggemma-2` is now wired on the laptop.** `llama-swap-intel.yaml` defines it
  in the `igpu` group with `--pooling mean --ctx-size 8192`, and `litellm-config.laptop.yaml`
  exposes it as `embeddinggemma-2`. Anything calling `/v1/embeddings` on the laptop should
  route through it. Do not "fix" it by pointing an entry at a chat model — a chat
  deployment cannot serve `/v1/embeddings`.

## Bifrost — evaluated and rejected (2026-08-24)

Migrated the gateway to Bifrost (`maximhq/bifrost`), ran it on `:4000` for a day, then
reverted. The motivation was per-request `reasoning_effort`, which LiteLLM was dropping
(see [LiteLLM](#litellm)). **Bifrost cannot carry that param for these models**, which
removed the only reason to switch:

- `reasoning_effort` is a *known* field: Bifrost parses it into
  `ChatParameters.Reasoning.Effort` and rewrites it in `normalizeOpenAIReasoningEffort()`
  (`core/providers/openai/utils.go`). `xhigh` is honoured **only for GPT-5.x** and
  downgraded to `high` for everything else (maximhq/bifrost#4460). Qwen3.8's template
  defines `xhigh`/`medium`/`low` and **not** `high`, so the downgrade lands off-vocabulary.
- `x-bf-passthrough-extra-params: true` does **not** rescue it. Passthrough applies to
  unknown extra params; a known field is normalized regardless. Routing the effort through
  `chat_template_kwargs` instead does survive, but only opencode can send that shape —
  Hermes' main turn emits the top-level field and has no `extra_body` hook (only
  auxiliary tasks do), so half the fleet would still be broken.

Secondary deltas, all survivable, none worth the above: no config-level cross-tier
`fallbacks:` (only per-request `"fallbacks": [...]`), no per-key spend tracking, and
`/v1/models` may not advertise token limits.

**Do not re-attempt without first checking whether `normalizeOpenAIReasoningEffort()`
still rewrites non-GPT-5 efforts.** That single function is the whole blocker.

## Measured performance — desktop Strata (2026-10-18)

First real run of the desktop tier; full write-up in
[`reports/strata-report-2026-10-18.md`](reports/strata-report-2026-10-18.md). Measured with
`llm-benchmarking` (`smoke.py --profile desktop`, `llmbench.py --tests all --rounds 3`),
single model, so the harness's cache-flushing alternation does not apply — rounds agreed
here (prefill 2036/2055/2036 t/s), so it did not bite.

| model | prefill | decode | **deep** | acc s/d | tools | quality | think | approval |
|---|---|---|---|---|---|---|---|---|
| `qwen3.8-flash-next` (direct `:8080`, r3) | **2036 t/s** | **111.7 t/s** | **113.5 t/s** | 53%/71% | 4/4 | 4/4 | on | PASS |
| `qwen3.8-flash-next` (through LiteLLM `:4000`, r2) | 2039 t/s | 110.2 t/s | 111.8 t/s | 51%/68% | 4/4 | 4/4 | — | PASS |

- **LiteLLM costs nothing measurable** (deep 111.8 vs 113.5 t/s, inside round noise).
- **≈3.2× the laptop's main agent model on deep decode** (113.5 vs `gemma-4-26b-a4b`'s 35.0),
  with `quality` 4/4 including the `terse_title` case that has failed elsewhere.
- `longctx`: needle found in **49 998 tokens**, 2392 t/s prefill, 20.9 s.
- Engine totals over the session: 64.7% MTP draft acceptance (4678 offered / 3027 accepted);
  short turns 96-154 t/s at **82.8-91.2% expert-cache hit** (+2.5-5.1% of routed experts
  over PCIe).
- Resources: `arena_mib` **33 812** (33.0 GiB — the 40 GiB pin is a ceiling, not the working
  size), expert cache 9775 MiB / 7127 slots, **418 MiB VRAM free**, 41.7 GB cgroup, 51.7/94
  GiB host RAM, zram 3 GB in use. Host stayed responsive; the engine's own Swap stayed 0.
- **Startup:** first boot ≈6.5 min (1.5 min pack + 5 min MTP fetch/pack + load); warm restart
  **20 s** wall, experts 33.02 GiB at **10.18 GiB/s**.
- **Vision on real 1280px images** (not the harness's 1×1 PNG): read `STRATA`, listed
  `Red circle / Blue square / Green triangle`, and transcribed a text card exactly — ~3 s
  each, with the encoder on the CPU.

### Context raised to 262144 (2026-10-19) — measured

One reinstall pass (`CONTEXT=262144`, `STRATA_REINSTALL=1`), config/MTP/pack reused, ready in
30 s. `/health` `max_context: 262144`, `/v1/status` native and `max_positions` **262144**;
`arena_mib` **unchanged at 33 812** and `expert_cache_mib` 9 543 with `vram_free_mib` 418 —
exactly as predicted: the window costs RAM, not VRAM.

| test | result |
|---|---|
| perf (r3, ~8.6K prompt) | prefill **2041 t/s**, decode 109.9, deep **107.4 t/s** (131K measured 113.5 — inside the round spread), acc 52%/65% |
| tools / quality | 4/4 / 4/4 (unchanged) |
| longctx, 120 895-token prompt | needle found; engine read it in ~45 s; decode 119.7-147.7 t/s; 83.8% expert-cache hit |
| longctx, **197 451-token prompt** | needle found; **engine read the whole prompt in 61 s** (~3 230 t/s effective); decode 132.1-156.3 t/s; **95.5% expert-cache hit** |
| gateway (`:4000`) | `PONG` in 0.6 s |
| host | RAM 54/93 GiB used, zram 4.7 GB data (the deep-context runs pushed swap; the pinned arena/KV cannot be swapped) |

**Harness caveat for this backend:** `llmbench.py`'s `ctx_tokens`/`prefill_tps` (from the
response's `timings`) **under-report on Strata** — it read `104 516 / 2 326 t/s` and
`131 915 / 2 159 t/s` where the engine's own log shows `120 895` and `197 451` tokens read
(the rest looks like prompt-reuse accounting). **Quote the engine log for Strata long-context
numbers**, not the harness fields; `found`/`empty` from the harness remain reliable.

### Measured performance (laptop)

Absolute values drift 20-30% with load and thermals — **only compare models measured in
the same session.** Ratios have been stable across every repetition.

| device | model | prefill | decode (deep) | VRAM |
|---|---|---|---|---|
| RTX 5070 | `tiel-coder-35b` **(strata-poly, container `strata`; resident; 131K, UD-Q3_K_XL read in place, vision on CPU)** | **1704 t/s** | **63.3-65.1 t/s** (51.2 round-1 warm-up), shallow 59.7 | ~7544 MiB (elastic expert cache, 255 free) |
| RTX 5070 | `gemma-4-26b-a4b` **(on-demand since 2026-10-18; MTP, vision, 131K, N=27)** | **1358 t/s** | **35.0 t/s** (34.8 shallow), acc 62%/75% | ~6974 MiB at load, 7418 after a 1280px image |
| RTX 5070 | `tiel-coder-35b` **(default agent since 2026-10-18; MTP, vision on CPU, 131K, UD-Q3_K_XL, N=35, ub2048)** | 1442 t/s | **40.1 t/s** (31.7 shallow), acc 47%/81% | ~7262 MiB at load, 7316 after a 1280px image |
| RTX 5070 | `qwen3.6-35b` **(Q3_K_XL; deleted 2026-10-19)** | 1533 t/s | 39.9 t/s (33.3 shallow), acc 56%/84% | ~7040 MiB at load, 7424 after a 1280px image |
| RTX 5070 | `lfm2.5-24b` *(retired 2026-10-18, weights deleted)* | 1804-2032 t/s | 33.9-37.3 t/s (39.6-41.3 shallow) | ~7278 MiB |
| RTX 5070 | `tiel-coder-35b` *(retired 2026-10-18, weights deleted)* | 897 t/s | 40.5 t/s (38.1 shallow), acc 47%/55% | ~7402 MiB, RSS 18.6 GB |
| RTX 5070 | `qwen3.6-35b` *(retired 2026-10-17; MTP, 128K)* | 991 t/s | 46.3 t/s (41.2 shallow), 36.9 @118K | ~7275 MiB |
| RTX 5070 | *no-MTP control* **(arm removed)** | 410 t/s | 29.7 t/s (35.3 shallow) | ~6100 MiB |
| RTX 5070 | `gemma-4-26b` *(retired; MTP, vision, 128K)* | 1267 t/s | 26.3 t/s (25.3 shallow) | ~7105 MiB |
| RTX 5070 | `gemma-4-e4b` *(MTP, vision, 128K, qat, q8_0 KV)* | **3114 t/s** | **134.8 t/s** (143.5 shallow), acc 50%/66% | ~7432 MiB |
| Arc iGPU | `lfm3-omni-2b` Q8_0 **(on request; `ttl: 600`)** | 1778 t/s @30.2K tokens | 34.0 t/s (deep 27.6 @30.2K) | ~3.4 GiB Arc + ~0.45 GiB host when loaded |
| Arc iGPU | `gemma-4-e2b` **(on request; `ttl: 600`)** | 713 t/s | 14.4 t/s (17.4 shallow) | ~3.5 GB while loaded |
| Arc iGPU | `embeddinggemma-2` | embeddings only | — | ~3.5 GB RAM |
| CPU | whisper.cpp `large-v3-turbo` (ASR, not an LLM) | — | 18.5-20.6 s / 60 s clip, `-t 8` | host RAM |

### Decode is two numbers, and mixing them wastes days

- **shallow** — generation from a fresh short prompt (~0 context). The `tg128`-equivalent,
  and what almost every figure quoted online means.
- **deep** — generation continuing from a ~6.5K prefill. What an agent turn actually does,
  because Hermes sends a large system prompt every time.

**Judge an agent tier on `deep`.** This table once recorded `qwen3.6-35b` at 14.9 t/s;
re-measured on the *unchanged* config it was 29.3 deep / 33.5 shallow. The old number was
a hand-measured deep figure from before `bench/` existed and was never comparable to
anything since — it triggered an entire optimisation effort against a problem that did not
exist. Rows marked *stale* above may have the same defect.

### Gemma 4 E4B QAT — fastest decode on 8GB (2026-08-25)

The QAT variant (`gemma-4-E4B-it-qat-UD-Q4_K_XL.gguf`, 4.0 GB) with its own projector
(`gemma-4-e4b-qat-mmproj-F16.gguf`) and `q8_0` KV cache: **7432 MiB total VRAM**, MTP
51%/70% acceptance at **110-112 t/s decode**, **3275 t/s prefill**. Nearly 2x qwen3.6-35b
decode despite being ~1/80th the size — dense model, no CPU expert gather penalty, and
the RTX 5070's bandwidth is fully utilized. Smaller KV cache types (q5_1) caused memory
spill to system RAM and halved decode speed; `q8_0` stays entirely in VRAM. Full
`llmbench.py --tests all` benchmark pending.

**Benchmark note:** when testing a single model, `llmbench.py` rounds 2-3 report ~100 t/s
prefill — this is a prompt cache hit artifact, not real prefill. Always test with ≥2
models so the alternation flushes the cache and every round measures cold prefill.

### Gemma 4 26B-A4B on RTX 5070 8GB — default agent for a few hours, now on-demand (2026-10-18)

`gemma-4-26B-A4B-it-qat-UD-Q4_K_XL.gguf` (14.25 GB) + `mmproj-F16.gguf` +
`mtp-gemma-4-26B-A4B-it.gguf`, **one entry** carrying all three. It replaces
`tiel-coder-35b` and `lfm2.5-24b` as the default agent model, the delegation target and
every Hermes auxiliary role; both predecessors' GGUFs are deleted. `gemma-4-e4b` stays as an
on-demand fallback (nothing routes to it by default) and the iGPU tier is embeddings only.

```yaml
--n-gpu-layers 99 --n-cpu-moe 27 --ctx-size 131072 --parallel 1
--flash-attn on --cache-type-k q4_0 --cache-type-v q4_0
--batch-size 2048 --ubatch-size 1024 --cache-reuse 256
--threads 6 --load-mode none
--spec-type draft-mtp --spec-draft-n-max 2
--temp 1.0 --top-k 64 --top-p 0.95 --min-p 0.0 --repeat-penalty 1.0
ttl: 0
```

**The N walk, and why the answer is 27 not ~22-25.** Vision gates it: the projector's
encoder buffer is a transient allocation on top of the loaded model, so a config that
passes every text test can still die on an image.

| N | VRAM at load | real 1280px image | deep | acc s/d |
|---|---|---|---|---|
| 25 | 7788 MiB | not tested (above budget) | — | — |
| 26 | 7382 MiB, 769 MiB free | **`upstream process exited unexpectedly`, HTTP 502** | 35.7 | 62%/75% |
| **27 (promoted)** | **6974 MiB** | **passed, ends at 7418 MiB (733 free)** | **35.0** | 62%/75% |

~407 MiB per expert layer. **This is the third time a config has passed `llmbench`'s 1×1
PNG and then crashed on a real image** — at 769 MiB free the encoder buffer did not fit;
`vision: yes` from the harness means "the projector is wired up", nothing more. Generate a
1280px image with a word in it before promoting anything with `--mmproj` on this card.

**VRAM precedents are not budgets.** The old `gemma-4-26b` ran N=30 at ~7105 MiB, so N=30
looked obviously safe for a same-size file — it is not, because this is a different quant
recipe and the promoted config also carries the 1.19 GB projector. Measure, never inherit.

**The projector and the 131K window live in one entry on purpose.** With 8 GB there is no
room for a second vision entry, and a separate text-only entry would mean a cross-model swap
(13.27 GiB, ~15 s) every time a turn touched an image. One entry, both capabilities, and
`--flash-attn on` with `q4_0` KV pays for the window: 53,574-token needle ingested at
**1236 t/s in 43.3 s**.

**Thinking has no ladder, and that is load-bearing.** llama.cpp's gemma4 parser hardcodes
`supports_thinking=true`; `low`/`medium`/`high` are all identical to "on" — only top-level
`reasoning_effort: "none"` (or `chat_template_kwargs: {"enable_thinking": false}`, a
JSON boolean) turns it off. Measured both directions on the promoted config: no control →
201 reasoning chars; `"none"` → **0 reasoning chars, `content` answered, `finish: stop`**.

- **Never add `--reasoning off` or `--reasoning-budget 0`.** The first makes thinking
  unreachable for Hermes; the second leaks the trace into `content` (the documented failure
  mode, re-confirmed on the tiny tier). The request field is the only correct off switch.
- **`approval` and `title_generation` keep `reasoning_effort: none`**, and the LiteLLM entry
  must carry `allowed_openai_params: ["reasoning_effort"]` or `drop_params: true` eats it
  silently. Verified through the gateway: `APPROVE`, `finish: stop`, **0 reasoning chars**,
  within the 16-token budget.
- **The bench had to be fixed for this model.** `llmbench.py` sent
  `chat_template_kwargs: {"reasoning_effort": "low"}` on every test, which is a no-op on
  Gemma 4, so `t_approval_shape` reported EMPTY/FAIL on a model that works. It now sends
  top-level `reasoning_effort: "none"` in the approval probe only, and `smoke.py` probes
  `gemma-4-26b-a4b` instead of the removed `gemma-4-e2b`.

**MTP n-max, measured interleaved with `gemma-4-e4b`** (3 rounds, `--perf-lines 320`):

| n-max | shallow | **deep** | acc s/d | tools | quality |
|---|---|---|---|---|---|
| 1 | 32.9 | 32.2 | 73%/87% | — | — |
| **2 (promoted)** | **34.7** | **35.7** | 62%/75% | 4/4 | 4/4 |
| 3 | 31.6 | 37.3 | 52%/79% | 4/4 | 4/4 |

n-max 3 is **not** promoted: its deep edge (1.6 t/s) is inside this box's session noise,
shallow is 9% *worse*, and n-max 3 is the one parameter this file has twice caught being
non-lossless on an earlier build. n-max 2 also survives the quality gate and a 1470-char
thinking trace clean, so there is nothing to buy here. Re-check 3 after a llama.cpp upgrade.

**Full suite, same session, 3 interleaved models** (`--tests all --rounds 3`, run while the
retiring models were still resident so they appear in the table):

| model | prefill | shallow | **deep** | acc s/d | tools | quality | vision |
|---|---|---|---|---|---|---|---|
| **`gemma-4-26b-a4b`** | 1358 t/s | 34.8 | **35.0** | 62%/75% | 4/4 | 4/4 | yes (real image) |
| `gemma-4-e4b` | 3114 t/s | 143.5 | 134.8 | 50%/66% | 4/4 | 4/4 | yes |
| `lfm2.5-24b` *(retired)* | 2032 t/s | 39.6 | 33.9 | — | 4/4 | 4/4 | no (expected) |

**The trade is explicit and accepted:** ~35 t/s deep against e4b's ~135 and lfm's ~34, for a
model that is also the vision model, the tool caller and the long-context reader, and which
removes both predecessors' cross-model swaps. It is a consolidation, not a speed play.

**Co-residency consequence (holds for whoever is default):** 13.27 GiB + e4b's 4.2 GiB
cannot share 8 GB, so pointing any Hermes `auxiliary.*` role at another model evicts the
main model and costs a full reload on the next turn. Every aux role therefore follows
`model.default` — gemma's day, then tiel's from the same evening.

**Client pins move with the model.** `~/.config/opencode/opencode.json` now defaults to
`custom/tiel-coder-35b` (`limit.context` 131072 / `limit.output` 32768, variants
`low`/`medium`/`xhigh`, `small_model` also tiel so title/summary calls do not swap). It
offers `gemma-4-26b-a4b` as the alternative and no longer lists the dead
`server-qwen3.8-27b`/`server-qwen3.6-35b` entries. Note the provider key is `custom`, so
model ids must be `custom/<name>` — the old `openai/...` prefix pointed at a provider that
does not exist. Without the `limit` pin OpenCode never compacts and grows until the server
rejects the request.

**One flag deliberately absent: `--cpu-range`/`--cpu-strict`.** At 131072 that pinning costs
**−10% decode** (42.3 vs 46.5 t/s) and −16% at 16K — the opposite of the 64K thread sweep
this file promoted it from. `--threads 6` alone is correct at long context. Related:
weight repacking is default-enabled and measured **~6% slower** for these Q4/Q4_K CPU-resident
experts (`-nr` 49.4 vs 46.3 t/s); the promoted entry leaves the default because that A/B did
not cover this model with MTP and a projector — re-measure before adding `--no-repack`.

### Tiel-Coder vs Qwen3.6-35B at Q3_K_XL — A/B, Tiel wins the slot (2026-10-18)

Both are 35B-A3B, Q3_K_XL, MTP bundled, 17.2 GB within 7 MB of each other, and run the
**identical flag set** (N=35, ub2048, n-max 2, CPU projector, temp 0.6 row). Tiel is
`peculiar-ragdoll/Tiel-Coder-35B-A3B-GGUF-MTP` — the same repo the retired Q4_K_XL tiel came
from; Qwen is the Unsloth repo. All rows same-session, interleaved.

| | **tiel** | qwen |
|---|---|---|
| deep | **40.1** (39.2-40.2) | 39.9 |
| prefill | 1442 | 1533 |
| decode (shallow) | 31.7 | 33.3 |
| acc s/d | 47%/81% | 56%/84% |
| 50K longctx | 50,173 @ 1458 t/s (34.4 s) | 49,968 @ 1513 (33.0 s) |
| tools / quality / approval | 4/4 / 4/4 / PASS | 4/4 / 4/4 / PASS |
| 1280px image | works, but reads `PLAYYUUS` | reads `PLATYPUS` |
| VRAM after image | 7316 MiB (835 free) | 7424 MiB (727 free) |
| scripted coding task | **1 attempt, 30.8 s** | 1 attempt, 61.6 s |

**Decision: tiel takes the slot — and became the default agent model the same day**
(`ttl: 0`, Hermes `model.default`, delegation, every `auxiliary.*`). Qwen's GGUF and projector
stay on disk, unwired. The rule was pre-committed: tiel within 10% on deep with 4/4
correctness → tiel wins on the agentic quality it was liked for, plus 2x the task speed. Deep
is a 0.5% tie; qwen's +6% prefill and +5% shallow are real but small.

**The old tiel speed penalty is gone, cause not isolated.** The retired Q4_K_XL tiel accepted
drafts at 47%/55% on an identical flag set and lost to Qwen's 68%/78%; this Q3_K_XL build
accepts **47%/81%** and ties on deep. Head revision, body quant, or both — do not assume it
is the head, the old follow-up already showed head precision was worth ~2 points.

**Where tiel is measurably worse: image OCR.** It reads the synthetic word as `PLAYYUUS`
deterministically (three runs) where qwen reads `PLATYPUS`. The projector matches and vision
works (1831 prompt tokens, `finish: stop`), but keep image work on `gemma-4-26b-a4b`.

**Spec knobs swept on tiel** (3 rounds each, interleaved with `gemma-4-e4b` so the 34 GB
two-model churn does not repeat):

| arm | deep | acc s/d | quality |
|---|---|---|---|
| **n-max 2, p-min default (promoted)** | **40.1** | 47%/81% | 4/4 |
| n-max 3 | 34.9 | 34%/59% | 4/4 |
| n-max 2 + `--spec-draft-p-min 0.8` | 28.8 | **87%/98%** | 4/4 |

`p-min 0.8` is the sharpest demonstration yet that acceptance and speed come apart: **98%
acceptance, 28% slower.** Same lesson as `n-max 3` — never promote a spec setting on its
acceptance number.

**Scripted task (fixed, reproducible):** a two-bug `stats.py` plus a hidden pytest suite,
identical prompt, up to 3 repair attempts. Both passed on attempt 1; tiel 30.8 s vs qwen
61.6 s. The difference is verbosity: on the thinking probe qwen spent 1386 reasoning chars
and returned empty content at 400 tokens, tiel answered in 188 chars / 58 tokens. That
terseness is the Sharp template doing what it is for.

### Qwen3.6-35B-A3B Q3_K_XL + CPU projector — the projector work (2026-10-18)

*(Qwen lost the slot to [tiel-coder-35b](#tiel-coder-vs-qwen36-35b-at-q3_k_xl--ab-tiel-wins-the-slot-2026-10-18);
its GGUF and projector were deleted on 2026-10-19. This section is kept because the
projector-placement measurements are what make either model fit on this card, and tiel
inherits the same flags.)*

Originally added as an **on-demand** third dGPU entry (`ttl: 600`), not a main-agent candidate;
it has since lost the slot to tiel and is unwired. Files:
`Qwen3.6-35B-A3B-UD-Q3_K_XL.gguf` (17.2 GB) + `qwen3.6-35b-mmproj-F16.gguf` (899 MB),
MTP n-max 2, N=35, 131072 ctx, q4_0 KV, `--batch-size 2048 --ubatch-size 2048`,
`--no-mmproj-offload`.

**The GPU-resident projector is what cost the decode, not the quant or the file size.**
Three arms, same session, 3 rounds each, gemma control stable at 34.0-35.1 deep:

| arm | N | deep | prefill | acc s/d | VRAM @load | 1280px image |
|---|---|---|---|---|---|---|
| projector on GPU | 37 | 36.0 | 1197 | 59%/78% | 7784 MiB | PASS, 519 MiB free |
| no projector (`--no-mmproj`) | 35 | 38.0 | 1210 | 56%/79% | 7040 MiB | rejected (clean) |
| **projector on CPU (`--no-mmproj-offload`)** | **35** | **39.8** | **1213** | **65%/79%** | **7040 MiB** | **PASS, 1405 MiB free, ~40 s** |

**The mechanism is the N it forces, not the 900 MB of weights.** With the projector on the
GPU, N=35 loads at 7784 MiB and dies on the first inference; one layer further (N=37) fits,
and those two CPU-resident expert layers cost **3.8 t/s** — N is the MTP-expensive axis on
this card. Moving only the projector's *execution device* to the CPU recovers that and keeps
vision in the same entry: no second model, no `--no-mmproj`, no cross-model swap.

**N=35 is the promoted value, and lower N buys nothing.** With the CPU projector the encoder
no longer needs GPU memory at all, so the usual "buy headroom by lowering N" has room to run:

| N | deep | VRAM after a 1280px image | free |
|---|---|---|---|
| **35 (promoted)** | **39.8** | 6746 MiB | **1405 MiB** |
| 34 | 38.7 | 7152 MiB | 999 MiB |
| 33 | 39.9 | 7482 MiB | 669 MiB |

Decode is flat inside noise (38.7-39.9) while headroom collapses — same conclusion as the
LFM2.5 tier: **N is a headroom dial here, not a speed dial.** N=35 keeps the largest margin.

**The freed VRAM belongs to `--ubatch-size`, not to more GPU residents.** At N=35/ub1024 the
entry runs 1217 t/s prefill with 1405 MiB free. Spending ~680 MiB on ub2048 buys **+26%
prefill (1533 t/s)** with decode unchanged (39.9 vs 39.4, noise) and draft acceptance at depth
actually rising (79% → 84%). Long context gains more: 49,968 tokens at **1513 t/s / 33.0 s**
against 1125 t/s / 44.4 s at ub1024 — faster than `gemma-4-26b-a4b`'s 1246 t/s on the same
run. It leaves **727 MiB free after a real 1280px image**, the same margin the promoted 26B
runs at (733 MiB), and it survives for the same reason the 26B does: the vision encoder's
buffer is on the CPU now, so the image path no longer competes with the compute buffer.

**Two levers tested and rejected on this entry (2026-10-18).** N=33 (two more expert layers
on the GPU): 39.5 vs 39.4 deep, noise, for 736 MiB of margin — the 35 CPU-resident layers,
not the 5 GPU-resident ones, set decode here. `--no-repack`: **38.5 vs 39.4, slower** — the
~6% repacking win recorded for Q4/Q4_K CPU-resident experts does not reproduce on Q3_K with
MTP + a projector, so the default (repacking on) stays.

**n-max 3 is still not lossless, and the verdict is config-dependent, not build-dependent.**
At N=37/GPU-projector on b11641 it scored `quality` 4/4 and deep 39.4 (vs 37.6 at n-max 2,
non-overlapping bands) — it looked promotable. At the final config (N=35/CPU projector) it
scored **`quality` 3/4** with deep 40.5. So "re-check n-max 3 after a llama.cpp upgrade" is
too weak a rule: **re-check it on the exact promoted flag set**, and treat any 3/4 as final.
Keep 2.

**Q3_K_XL is 17% slower than Q4_K_M — the floor rule survives.** 39.8 deep against the
retired Q4_K_M build's 46.3 is the biggest quant cost measured on this tier. It was accepted
anyway because the alternative was no vision on this entry, and the projector placement (not
the quant) is what makes vision affordable. Do not read this entry as evidence that 3-bit
K-quants are viable for CPU-offloaded MoE.

**What it is for: text-first work at +15% deep over the main agent.** Against
`gemma-4-26b-a4b` in the same run it is 39.8 vs 34.7 deep and 1213 vs 1361 prefill, equal on
`tools` 4/4 and `quality` 4/4, and longctx 49,968 tokens at 1125 t/s (44.4 s). Its image turn
is the trade: **~40 s vs a few seconds** with a GPU projector, because the encoder runs on the
laptop CPU. For interactive image work the main agent remains the right target
(`auxiliary.vision` still points at `gemma-4-26b-a4b`); qwen3.6-35b is for text-heavy
sessions that want the extra t/s and do not want a 13.27 GiB swap to get it.

**Flag placement trap:** `--no-mmproj-offload` is only meaningful next to `--mmproj`. Put it
after the `--mmproj` line; with no `--mmproj` at all the entry is text-only and returns
`image input is not supported - hint: ... you may need to provide the mmproj` — a clean
error, which is the correct behaviour for a projector-less entry.

### LFM2.5-24B-A2B on RTX 5070 8GB — retired 2026-10-18

*(Superseded by [Gemma 4 26B-A4B](#gemma-4-26b-a4b-on-rtx-5070-8gb--the-main-agent-model-2026-10-18).
`lfm2.5-24b` was replaced as the default agent model; its GGUF (QAD Q4_0) and the Q3_K_XL
A/B file are deleted. The tuning below is kept so the Q4_0/no-MTP path is not re-derived
from scratch.)*

**`lfm2.5-24b` beats the MTP incumbent on every axis, without MTP.** Head-to-head against
`qwen3.6-35b`, same session, 3 rounds, `--tests perf tools quality longctx`:

| model | prefill | decode | **deep** | tools | quality | longctx |
|---|---|---|---|---|---|---|
| **`lfm2.5-24b`** (QAD Q4_0, N=24) | **1804 t/s** | 41.3 | **37.3** | 4/4 | 4/4 | 45.9K @ **1732 t/s** (26.5 s) |
| `qwen3.6-35b` (MTP, N=35) | 883 t/s | 30.8 | 34.6 | 4/4 | 4/4 | 50.0K @ 891 t/s (56.1 s) |

**2.0x prefill, +34% decode, +8% deep, ~2x long-context ingest**, equal tools and quality.
Round 1 is a warm-up outlier for both (659/23.8 and 522/25.9) — compare within the session,
as always.

Config: `LFM2.5-24B-A2B-QAD-Q4_0.gguf` (13.58 GB), `--n-cpu-moe 24`, `--ctx-size 131072`,
`--ubatch-size 1024`, q4_0/q4_0 KV, `--load-mode none`, `--threads 6 --cpu-range 0-5
--cpu-strict 1`, **no `--spec-type`** (no draft head exists for this model), `--no-mmproj`
(text-only), `ttl: 0`. **7278 MiB VRAM, 873 MiB free, RSS 8392 MiB**, cold load 12-17 s.
RSS is the number that does not show in `nvidia-smi` and it matters here: **8392 MiB against
the 35B's 19.4 GB**, so ~11 GB of system RAM is handed back on this tier.

**QAD Q4_0, not Q4_K_M — and the "Q4_K_M is the floor" rule does not apply to it.** That rule
is about 3-bit K-quants and i-quants, whose *CPU* dequant cost outweighs the bytes they save
when experts are CPU-resident. Q4_0 is the cheapest 4-bit CPU dequant path, and this file is
quantization-aware-*distilled* — trained to recover Q4_0's accuracy — so it is a different
trade, not a smaller quant. Q4_K_M for this model is untested; bench it only if this file
fails a quality gate.

**N is calibrated, not inherited: ~322 MiB per expert layer on the GPU.** Measured by delta —
N=26 → 6634 MiB, N=24 → 7278 MiB — so **16 of the 40 expert layers are on the card**. N=22
would be ~7900 MiB / ~229 MiB free, inside the crash zone this stack has hit twice, and the
no-MTP sweep says two layers is worth ~0.2 t/s: **N=24 is the optimum, not a waypoint.** The
`N=35` below belongs to `qwen3.6-35b`; do not copy it.

**MTP is not required to win this tier.** `qwen3.6-35b` needs its draft head to reach 34.6
deep; LFM2.5-24B reaches 37.3 without one, because 2.3B active parameters plus 16
GPU-resident expert layers outrun the 35B's 35 CPU-resident ones. MTP stays the biggest win
*available to a given model* — see [MTP](#mtp--the-single-biggest-win-on-this-tier-2026-08-06) —
not a precondition for a fast laptop tier.

**`ttl: 0` pins against idle eviction only.** A request for `gemma-4-e4b` still evicts it
(8GB cannot co-locate them); it buys residency, not exclusivity.
Cold load is a one-off `--load-mode none` read of 13.58 GB.

**LiteLLM deliberately does not allowlist `reasoning_effort` for this model.** See
[LiteLLM](#litellm). It thinks before answering and prefixes `content` with a blank line, so
the `max_tokens=16` approval shape comes back empty — and would not string-match `APPROVE`
even if non-empty. **Do not point `approval` at it** without the `reasoning_effort: none`
treatment.

### Tiel-Coder-35B-A3B — retired 2026-10-18

*(Replaced by [Gemma 4 26B-A4B](#gemma-4-26b-a4b-on-rtx-5070-8gb--the-main-agent-model-2026-10-18);
GGUF deleted. It was evaluated and rejected on speed on 2026-10-17 and promoted anyway by
operator decision the same day — that decision is now superseded. Numbers kept for
reference.)*

`Tiel-Coder-35B-A3B-MTP-UD-Q4_K_XL.gguf` (22.75 GB, Q3_K_S MTP head, Sharp v22.5.0 template)
was benched as the coding-agent candidate against both incumbents, same session, 3 rounds,
`--tests perf tools quality approval thinking longctx` (no `vision` — its `--no-mmproj` is
deliberate; vision belongs to the iGPU tier). It **passes every correctness check and fails
every performance one**:

| model | prefill | shallow | **deep** | acc s/d | tools | quality | longctx |
|---|---|---|---|---|---|---|---|
| `tiel-coder-35b` (MTP, N=35) | 894 t/s | 34.8 | **37.5** | 46%/55% | 4/4 | 4/4 | 50.2K @ 891 t/s |
| `lfm2.5-24b` (no MTP, N=24) | **1918 t/s** | 43.7 | **44.7** | — | 4/4 | 4/4 | 45.9K @ 1805 t/s |
| `qwen3.6-35b` (MTP, N=35) | 939 t/s | 43.1 | **46.9** | **68%/78%** | 4/4 | 4/4 | 50.0K @ 929 t/s |

VRAM 7402 MiB (749 free), RSS **18555 MiB**, thinking clean (205 reasoning chars, content
non-empty — terser than LFM's 1039). Through the gateway with `reasoning_effort: "none"` it
returns `APPROVE` in 4 tokens, `finish: stop` — **the Sharp template honours the effort
ladder and the allowlist works**, so the approval-shape trap that hits LFM/`gemma-4-e2b` does
not apply here.

**Why it loses: MTP acceptance, not quant mix.** The main-body expert types are *identical*
to `qwen3.6-35b` (blk.39 `{Q3_K_M, Q4_K_S}`), and prefill is within 5% — so the file is not
a "smaller quant" problem. Decode is ~20% down because its draft head verifies at **46%/55%
against the incumbent's 68%/78%**; same-arch, same-size, same-N, only the head and template
differ. Prime suspect is the **recent head shrink Q8_0 → Q3_K_S** (revision ~Sep 2026, saves
~0.5 GB VRAM); the discriminating test would be the superseded Q8_0-head revision or the
non-MTP sibling repo carrying Ornith's own template — not run, no reason to spend more on a
loser.

**Consequence: promoted anyway on 2026-10-17 (user decision).** The measured costs above are
accepted in exchange for the coding-specialist behaviour (Ornith-1.5 post-training), which
`llmbench` does not measure. `tiel-coder-35b` replaces the local `qwen3.6-35b` entry in
`llama-swap-nvidia.yaml` and `litellm-config.laptop.yaml` (no LiteLLM fallback wiring — the
fallback block stays commented out; it was scrubbed to reference tiel). The Qwen3.6-35B GGUF
was deleted. Do not re-litigate the speed trade without a new llama.cpp build: deep is
~40 vs qwen's ~46, prefill ~897 vs ~991, RSS 18.6 vs 19.4 GB, and draft acceptance 55% vs
78% is structural (base model + Sharp template, not the head — see the follow-up below).

**Follow-up: the draft head is NOT the problem, and the superseded Q8_0 head does not fit
(2026-10-17).** The pre-refresh revision (Q8_0 head + Sharp v22.4.0) was rebuilt *without*
re-downloading it — the head is a contiguous tail block, so a ~895 MB ranged fetch (24 MB
header + 870 MB tail) plus the current file's body reconstructs it byte-for-byte
(23,259,486,752 bytes; non-head body verified identical by aligned range hashes). Results:

| arm (`--spec-draft-n-max` / head) | accept s/d | tools | quality | note |
|---|---|---|---|---|
| n-max 2 / Q3_K_S (current) | 47-51%/55% | 4/4 | 4/4 | control |
| n-max 2 / **Q8_0** | 45-51%/**57%** | 4/4 | 4/4 | needs N=36 |
| **n-max 3** / Q8_0 | 39%/53% | 4/4 | 4/4 | worse |

- **Head precision is not the acceptance lever**: Q8_0 is +2 pts deep, inside noise. The
  23-pt gap to `qwen3.6-35b`'s 78% is the base model (Ornith-1.5 post-training) and/or the
  Sharp template, not the quant.
- **The Q8_0 head does not fit at N=35**: its block-40 experts are GPU-resident and cost
  ~460 MB more; the server loads but the first inference OOMs. It needs **N=36** — which is
  exactly why upstream re-quantized the head. Do not "fix" tiel by going back a revision.
- **`--spec-draft-n-max 3` loses acceptance again** (39%/53% vs 45-51%/57%), corroborating
  the earlier `n-max 3` finding. Keep 2.
- **Corrected clean numbers (2-model run, 4 rounds):** `tiel-coder-35b` (Q3_K_S, n-max 2)
  **deep 40.5 t/s** (40.5/38.7/40.6/41.2 — stable), prefill 897, acc 47%/55%, tools 4/4,
  quality 4/4; `lfm2.5-24b` same session: deep **48.0**, prefill 1932. Tiel loses to LFM2.5
  on every axis (16% deep, half the prefill, 2.2x the RSS) and verifies drafts at 55% against
  the incumbent's 78%.
- **Vs `qwen3.6-35b` directly (2×22.7 GB, 45 GB working set — run was floor-limited):**
  tiel 28.0 deep vs qwen 26.6, so they are comparable *under that handicap*; with lfm's
  36 GB run showing tiel at 40.5 and qwen's own documented 46.3, the ordering is
  **qwen ≈ 46 > tiel ≈ 40 > (lfm 48 by a different mechanism)**. Tiel's only possible edge
  is coding quality, which `llmbench` does not measure — its measured costs are real:
  −15% deep vs qwen, −50% prefill and 2.2x RSS vs LFM2.5, and 55% vs 78% draft acceptance.
- **The earlier 3-way figures were invalidated by two unrelated interference sources:**
  (a) a runaway `python3` worker in `whisper_server` (`whisper-pro-asr:full`, the stack
  retired 2026-12-04) at 316-381% CPU
  and ~200 MB/s of reads — plain `podman stop` does not stick there, `restart: unless-stopped`
  relaunches it; (b) **interleaving three ~20 GB GGUFs** on this 62 GB box with zram 8/8 full —
  every swap re-reads 13-23 GB and kernel reclaim throttles the decode that follows. Under
  (b), *every* model read 15-27 t/s deep, including the recipe-benchmarked incumbent; the same
  configs read 40-48 t/s as a 2-model run. **Rule: bench at most 2 large models at a time
  here, and check `loadavg` + zram first.** It is not CPU throttling: P-cores boost to
  4.6-5.1 GHz under load and a single 700-token generation sustained 39.6 t/s.

## Running 26B/35B models on an 8GB card

Both large models are MoE, and ~90% of their weights are expert tensors any given token
never touches. `--n-cpu-moe N` keeps the expert tensors of the first N layers in system
RAM while attention, embeddings, norms and KV stay on the GPU. It composes with
`--n-gpu-layers 99` (ngl places layers, `--n-cpu-moe` overrides for expert tensors only)
and does nothing on dense models.

| model | layers | experts | quant | N |
|---|---|---|---|---|
| `gemma-4-26b-a4b` | 30 | 128 / 8 active | QAT **UD-Q4_K_XL** (14.25 GB) + MTP head + mmproj | **27** |
| `qwen3.6-35b` | 40 | 256 / 8 active | **UD-Q3_K_XL** (17.2 GB) + MTP head, projector on CPU | **35** |
| `tiel-coder-35b` *(retired)* | 40 | 256 / 8 active | UD-Q4_K_XL body + Q3_K_S head (22.75 GB) | 35 |
| `lfm2.5-24b` *(retired)* | 40 | 64 / 4 active | QAD-Q4_0 (13.58 GB) | 24 |
| `gemma-4-26b` *(retired; the older dense-ish 26B, not the -a4b)* | 30 | 128 / 8 active | UD-Q4_K_M (16.9 GB) + MTP head | 30 |

**`gemma-4-26b-a4b` is now the per-layer ratio to use: ~407 MiB of expert per layer** (N=25
→ 7788 MiB, N=26 → 7382, N=27 → 6974). The 8 GB card's ceiling with the projector resident
turned out to be **N=27, not the ~22-25 the plan estimated** — see
[Gemma 4 26B-A4B](#gemma-4-26b-a4b-on-rtx-5070-8gb--the-main-agent-model-2026-10-18).

**The `N` column is the 8GB laptop's value and belongs to this section only.** On the
24GB desktop the same model runs **no `--n-cpu-moe` at all** — every layer left on the CPU
there costs ~40% of decode. See *Qwen3.6-35B-A3B on 7900 XTX 24GB*.

### N is nearly free WITHOUT MTP and expensive WITH it — do not confuse the two

**Without MTP** (`--ubatch-size 512`, mmap, `--threads 6`, everything else fixed):

| N | mmproj | prefill | shallow | **deep** | VRAM |
|---|---|---|---|---|---|
| **34** | yes | 454 t/s | 37.2 | **31.4** | 6947 MiB |
| 33 | yes | 461 t/s | 37.3 | **31.8** | ~7452 MiB |
| 31 | no | 483 t/s | 38.8 | **31.7** | ~6100 MiB |

Three expert layers moved deep decode by 0.3 t/s — noise. That produced the old rule,
*"N does not buy deep decode, tune it for VRAM headroom."*

**With MTP that rule is wrong, by roughly 10x** (2026-08-06, promoted config, ctx held at
64K so only N varies):

| N | prefill | shallow | **deep** |
|---|---|---|---|
| **34** | 1329 t/s | 43.3 | **47.6** |
| 38 | 1278 t/s | 39.3 | **44.3** |

**Four layers cost 3.3 t/s (-7%)**, where three used to cost 0.3. The likely mechanism:
MTP verifies 2-3 tokens per step, so each step does several times the expert-gather work
of a batch-1 decode — which makes *where the experts live* matter far more than it did.

**Consequence: do not nudge N upward for headroom on an MTP config.** Buy headroom by
dropping `--ubatch-size` first (2048 → 1024 costs prefill, which has 3x of margin, instead
of decode, which has none). N=34 is the promoted value and should stay unless a load
actually fails.

### 128K is the default, bought with `ubatch` not `N` (2026-08-06)

**`--ctx-size 131072`, `--n-cpu-moe 35`, `--ubatch-size 1024`.** The separate
`qwen3.6-35b-128k` entry is gone — one model, one window.

This came from an OpenCode failure: `request (72027 tokens) exceeds the available context
size (65536)` at session step 12. **The suspected cause — `AGENTS.md` being too big — was
wrong.** This file is ~12-14K tokens, under 20% of a 64K window. The 72K was system prompt +
tool schemas + this file + file reads + twelve turns of history.

The route to a bigger window is the thing worth remembering:

| ctx | N | ubatch | prefill | **deep** | accept @depth | free VRAM |
|---|---|---|---|---|---|---|
| 64K | 34 | 2048 | 1322 t/s | 47.1 | 77% | 442 MiB |
| 96K | 34 | 2048 | — | — | — | **OOM** |
| 96K | 35 | 2048 | 1316 t/s | 46.0 | 77% | 390 MiB |
| **96K** | **34** | **1024** | 1004 t/s | **48.1** | **80%** | 408 MiB |
| 128K | 34 | 1024 | — | — | — | **OOM** |
| 128K | 34 | 512 | — | — | — | 294 MiB (surrenders 3x prefill) |
| **128K (promoted)** | **35** | **1024** | **989 t/s** | **46.8** | 78% | 468 MiB |
| 128K | 36 | 1024 | 975 t/s | 43.5 | 71% | 932 MiB |

**This confirms the ubatch-before-N rule empirically for the first time.** At 96K the two
routes were measured head to head: `ubatch 2048 → 1024` cost **zero decode** (48.1 vs 47.1)
while `N 34 → 35` cost 2.3%. The rule was previously inferred from an N-sweep; it now has a
direct comparison behind it.

**N=36 is far worse than the linear model predicts.** Two layers past 35 cost 3.3 t/s, not
the ~1.6 the earlier sweep implied, and draft acceptance drops 78% → 71%. Do not assume the
N penalty is linear.

Validated at full size, not just at load: **118,018-token prompt, needle found, 406 MiB
still free**, TTFT 157s, decode 36.9 t/s at depth. `tools` 4/4, `quality` 4/4.

**`gemma-4-26b` (now retired) needed the same treatment and it was not optional.** At 128K/N=30/ub2048 it
loaded with **22 MiB free** — unusable, and exactly the shape that has crashed this stack
twice. Dropping to `ubatch 1024` took it to **642 MiB**, and it survives a 1280px image at
588 MiB.

**Cost of the window: prefill 1322 → 989 t/s (-25%).** Decode is unchanged-to-better. That
is the right side of the trade for this stack — a window that truncates is a correctness
problem, a slower prefill is a comfort problem.

### `qwen3.6-35b` is a hybrid, so context is cheap

`full_attention_interval: 4` — only **10 of 40 layers** carry a KV cache; the rest are
SSM/Mamba blocks with constant state. KV at 64K with `q4_0` is ~360 MiB. Halving
`--ctx-size` frees under 200 MiB, so **context reduction is not a VRAM lever here.**

### `-ctk q8_0` is a legitimate hypothesis but is NOT free — analysed, not run (2026-08-09)

The claim doing the rounds: `q4_0` K at long context corrupts tool-call JSON and
hallucinates file paths, K being more sensitivity-critical than V, so run `-ctk q8_0 -ctv
q4_0`. Worth testing — **but it is usually pitched as cheap, and on this box it is not.**

Arithmetic from the row above: KV at 64K/`q4_0` ≈ 360 MiB → 128K ≈ 720 MiB, of which K is
~360 MiB. Promoting K to `q8_0` roughly doubles that half: **~+360 MiB against the 468 MiB
free** in the promoted 128K config. This stack has crashed twice at ~22 MiB free. So it has
to be bought — `--ubatch-size 1024 → 512` (surrenders 3x prefill) or a smaller window
(frees only ~180 MiB, per the hybrid note above). **It is nearly free in a no-MTP parallel
variant**, which returns ~1.1 GB — see
[Parallel subagents](#parallel-subagents--analysed-not-measured-2026-08-09).

Gate it on `llmbench.py --tests tools quality` and retry counts, **not on t/s** — the whole
claim is about correctness. Same 30-step agent task both ways, count retries.

### Prompt cache on a hybrid model — `-cram`/`-ctxcp` are suspect (2026-08-09)

Upstream issue **#24055**, *"Context checkpoints always invalidated on hybrid/recurrent
models"*: the server logs `forcing full prompt re-processing due to lack of cache data
(likely due to SWA or hybrid/recurrent memory)` and **`--cache-reuse`, `--ctx-checkpoints`
and `--cache-ram` are all rendered ineffective.** Introduced at commit `e98cb51`, **still
open**. `qwen3.6-35b` is exactly the affected shape.

**Do not conclude prompt caching is broken here — it is not.** Live `/slots` on this build,
2026-08-09, mid-request: `n_prompt_tokens: 48360`, `n_prompt_tokens_cache: **42839**`. The
**in-slot contiguous prefix** path works fine. It is **checkpoint restore** (resuming from
the middle of a diverged context) and **idle-slot save** that are suspect. Keep the two
apart when reading any future measurement.

**`-cram 32768` does not fit this box.** The suggestion to crank `--cache-ram` because
"you have 64GB" ignores where the RAM already went:

| | measured 2026-08-09 |
|---|---|
| llama-server RSS (`--load-mode none`, no mmap) | **19.4 GB** |
| stated ceiling for llama-server | 30 GB |
| system | 48/62 GB used, **swap 7/7 GB consumed** |

Ceiling for `-cram` is therefore ~**10240**, not 32768. And it is likely unnecessary at any
size: a full 128K slot state at `q4_0` is ~720 MiB, so the **8192 default already holds ~11
of them**. `--cache-idle-slots` additionally *requires unified KV*, so it is downstream of
the parallel-slots decision entirely.

### CPU thread count: fewer, faster threads win

`--n-cpu-moe` puts ~92% of weights on the CPU, so decode is gated by CPU expert
dequant+gather. Topology: `0-5` P-cores 5400 MHz, `6-13` E-cores 4500 MHz, `14-15` LP-E
2500 MHz.

| `--threads` / affinity | prefill | shallow | **deep** |
|---|---|---|---|
| unset (spawns 16) | 448 t/s | 34.2 | 30.5 |
| `14 --cpu-range 0-13 --cpu-strict 1` | 455 t/s | 25.0 | 22.3 |
| `12 --cpu-range 0-11 --cpu-strict 1` | 453 t/s | 25.0 | 22.2 |
| `8 --cpu-range 0-7 --cpu-strict 1` | 453 t/s | 33.7 | 26.8 |
| **`6 --cpu-range 0-5 --cpu-strict 1`** | 453 t/s | **36.9** | **31.6** |

**The obvious hypothesis is wrong.** "The two 2500 MHz LP-E cores gate llama.cpp's per-op
barrier, so exclude them" predicts `-t 14` wins. It is the second-*worst* setting tested,
below leaving all 16 unpinned. The real rule is fewer, faster threads: the expert gather
is synchronisation-bound, not throughput-bound, so mid-speed cores cost more in barrier
overhead than they add.

**Prefill is flat (448-455) across every setting** because it is GPU-bound. Never tune
threads on a prefill number.

### `--ubatch-size 2048` triples prefill on the dGPU (2026-08-06)

The dGPU ran `--batch-size 1024 --ubatch-size 512` for months. It was **inherited, never
swept** — the documented ubatch sweep further down was on the *Arc iGPU*, where 1024 won
and 2048 regressed. **That result does not transfer to the dGPU:**

| ubatch (dGPU, MTP, N=34) | prefill | deep |
|---|---|---|
| 512 | 334-431 t/s | 44.9 |
| **2048** | **1011-1324 t/s** | 46.4-46.9 |

~3x prefill for no decode cost. At 50K context the needle prefill dropped **122.9s → 41.7s**.
Cost is VRAM: the compute buffer grows, leaving **442 MiB free** at N=34 (vs ~1040 at
ubatch 512). Stable through a full 50K run, but there is no room left for a vision
projector — which is fine only because vision moved to the iGPU. **Drop to `ubatch 1024`
before raising `--n-cpu-moe` if headroom is ever needed** — with MTP, N is the expensive
lever and prefill is the one with margin.

`gemma-4-26b` (retired) was later measured properly (see below) and the propagated flags held up:
**616 → 1621 t/s prefill, 17.9 → 24.9 t/s deep.** The propagation guess was right, but it
was a guess until measured.

### `--load-mode none` beats mmap when experts are CPU-resident

llama.cpp emits this on every load with `--n-cpu-moe`: *"tensor overrides to CPU are used
with mmap enabled - consider using --no-mmap for better performance."* It is right.

| load mode | prefill | deep |
|---|---|---|
| mmap (default) | 334 t/s | 44.9 |
| **`--load-mode none`** | **667 t/s** | **48.6** |

**This is not about memory pressure** — see the negative result below. It is mmap
indirection on the expert-gather path, which decode hits on every token.

The obvious objection — that reading 22.6 GB upfront lengthens every llama-swap TTL
reload — **was measured and does not hold: cold load + first response is 18.7s**, inside
the 15-30s swap the tier already pays. `--mlock` remains rejected (it fights TTL); `none`
does not, because it does not pin.

### Gemma 4 MTP — works on b10257+, and it *frees* VRAM (2026-08-06)

**`gemma4-assistant` loads fine on b10276.** Community reports that Gemma-4 MTP needs
am17an's branch do not apply to this image.

**Gemma's MTP head is a SEPARATE file, unlike Qwen3.6's.** Unsloth's wording ("an
additional MTP file inside a separate folder within the GGUF package") means the *repo* has
an `MTP/` folder — the GGUF itself does not bundle it. Verified by parsing both Gemma GGUFs'
tensor tables: 658 tensors each, **zero** MTP/draft/assistant tensors. So Gemma needs
`--model-draft`; Qwen3.6 must not have it.

`mtp-gemma-4-26B-A4B-it.gguf` (252 MB, the current repo) / `mtp-gemma-4-26B-A4B-it-Q8_0.gguf`
(462 MB, superseded) are `gemma4-assistant`, 4 blocks,
`embedding_length_out = 2816` — which **must match the target's `n_embd`**, same rule as
projectors. Check it before assuming a head fits a model.

| config | N | prefill | **deep** | accept s/d | free after 1280px image |
|---|---|---|---|---|---|
| Q4_K_M, no MTP | 26 | 1721 t/s | 22.8 | — | 412 MiB |
| Q4_K_M + MTP | 28 | 1660 t/s | **26.1** | 65%/75% | **104 MiB** — too thin |
| **Q4_K_M + MTP (promoted)** | **30** | 1621 t/s | **24.9** | 60%/75% | **1172 MiB** |

**MTP nets VRAM here rather than costing it** — the opposite of Qwen, where it had to be
paid for by dropping vision. Offloading N=26→30 frees ~1.7 GB while the head consumes only
462 MB, so the promoted config is **both faster and safer** than the non-MTP one it replaced.
N=28 is faster still (26.1) but leaves 104 MiB after a real image, which is inside the crash
zone for a model that exists to be a *fallback*.

**The built-in vision test cannot catch this.** `llmbench`'s `t_vision` sends a **1x1 PNG**,
which barely allocates an encoder buffer — it passed at 104 MiB free. The margin only became
visible with generated 768px and 1280px images. Treat a `vision: yes` from the harness as
"the projector is wired up", not "vision is safe at this headroom".

### Quant: Q4_K_M over Q4_K_XL again (2026-08-06)

Same flags, 3 rounds, both without MTP:

| quant | prefill | deep | tools | quality |
|---|---|---|---|---|
| **UD-Q4_K_M** | 1722 t/s | 22.8 | 4/4 | **4/4** |
| UD-Q4_K_XL | 1718 t/s | 22.8 | 4/4 | **3/4** |

**Speed is a dead heat**, so quality decided it: Q4_K_XL reasoned 4296 chars on
`terse_title` and hit the cap with empty content; Q4_K_M answered cleanly. Same direction as
the Qwen result (Q4_K_M 31.4 vs Q4_K_XL 30.4). Caveat: that is *one* prompt — the
speed tie is what makes it a free choice, not the strength of the quality evidence.

**Known quirk:** Gemma wraps `extract_json` output in ``` fences where Qwen returns bare
JSON. It passes the substring check, but a caller doing `json.loads()` on raw content will
break. Same behaviour noted for `gemma-4-e2b` in the tiny tier.

### Page-cache eviction is NOT a bottleneck here — do not re-investigate

zram swap sits at 8G of 8G and ~20 GB of experts live in page cache, which looks alarming
and is not. Sampled through sustained decode: `maj_flt` **7902 → 7904 over a minute**
(2 faults), `VmSwap=0` throughout, `vmstat so=0`. RSS climbing 10.7 → 16.3 GiB is mmap
warm-up, not thrash. The full zram is stale allocation, not live pressure.

### Quant choice for CPU-offloaded MoE

Head-to-head at identical threads, same session, 3 rounds:

| quant | prefill | shallow | deep | VRAM |
|---|---|---|---|---|
| **UD-Q4_K_M** | 411 t/s | 36.6 | **31.4** | 6985 MiB |
| UD-Q4_K_XL | 408 t/s | 35.6 | 30.4 | 7103 MiB |

Small but consistent every round, for 118 MiB less VRAM. Earlier, `UD-IQ4_XS` (17.7 GB)
lost to `UD-Q4_K_XL` on decode (10.0 → 14.9) while winning prefill (535 → 395): i-quant
dequantisation is markedly more expensive on the CPU, which is where the experts live, but
the smaller file fits two more expert layers on the GPU and prefill activates many experts
per batch. *(That IQ4_XS row is **superseded** — measured pre-`deep`, pre-thread-tuning,
pre-MTP. It is not comparable to anything current and was not re-run, because a non-MTP
config can no longer be promoted.)*

### Q4_K_M is the floor — smaller K-quants lose too (2026-08-06)

`UD-Q3_K_XL` is 24% fewer expert bytes than `UD-Q4_K_M` and a K-quant, so it isolates the
question IQ4_XS confounded: *does a smaller expert footprint buy decode when dequant cost
is held cheap?* Both MTP builds, every other flag identical, same session:

| quant | prefill | shallow | **deep** | accept s/d | tools | quality |
|---|---|---|---|---|---|---|
| **MTP-UD-Q4_K_M** | 1331 t/s | 42.0 | **47.6** | 60%/77% | 4/4 | 4/4 |
| MTP-UD-Q3_K_XL | 1477 t/s | 37.8 | **43.3** | 58%/78% | 4/4 | 4/4 |

**Answer: no. Q3_K_XL is 9% slower on deep decode despite reading 24% fewer bytes.**

Acceptance is identical (58%/78% vs 60%/77%), which **rules out the obvious explanation** —
Q3's weaker weights do *not* produce a worse draft head. The cost is dequantisation: Q3_K's
3-bit packing takes more CPU work per weight to unpack than Q4_K, and on this AVX2-only CPU
that outweighs the bytes saved. Prefill moves the other way (+11%) because prefill is
GPU-bound.

**Two independent quant families now lose the same way** (IQ4_XS, Q3_K_XL). The rule for
this hardware: **Q4_K_M is the floor. Going smaller costs more in dequant than it saves in
bytes.** Do not re-test this a third time without a new reason — e.g. a llama.cpp release
with reworked Q3_K/i-quant CPU kernels, or a CPU with AVX-512/AMX.

At 128K, Q4_K_M also stays ahead (36.4 vs 33.7 deep), so Q3_K_XL wins on no axis. Both
Q3_K_XL files (~34 GB) can be deleted.

**Re-confirmed 2026-10-18 on b11641, for a new reason, and it still loses.** Q3_K_XL was
re-introduced on the hypothesis that a smaller file would leave room for a GPU-resident
projector at N=35. It did not fit at N=35, and text-only it measures **38.0 deep against the
Q4_K_M build's 46.3 — a 17% quant cost**, worse than the 9% originally recorded. The entry
was kept anyway because vision was made affordable by moving the projector to the CPU, not by
the smaller quant — see
[Qwen3.6-35B-A3B Q3_K_XL + CPU projector](#qwen36-35b-a3b-q3_k_xl--cpu-projector--on-demand-2026-10-18).
The floor rule stands: do not cite that entry as licence for 3-bit K-quants on CPU-offloaded
MoE.

**File size alone does not predict VRAM.** Non-expert tensors are always GPU-resident, and
quant recipes differ in how they treat them. Unsloth's Q4_K_XL and Q4_K_M both keep
`attn_qkv`/`ssm_out` at Q8_0 (2.68 vs 2.56 GB non-expert), but a third-party Q4_K_M of the
same model used Q5_K/Q4_K there — 1.65 GB, freeing ~983 MiB. Read the tensor table before
predicting.

### The vision floor moves with the quant, and text tests will not find it

`qwen3.6-35b` on Q4_K_XL survived images at 7539 MiB and **crashed at 7743** (`upstream
process exited unexpectedly`, HTTP 502, process gone). The older IQ4_XS build crashed at
N=30 for the same reason: ~600 MiB of headroom cannot supply the vision encoder's compute
buffer.

**Every crashing configuration passes a full 6524-token text prefill.** Always send an
image after re-tuning `--n-cpu-moe` on a model with `--mmproj`.

## Vision / mmproj — the #1 gotcha

Each vision model needs the projector built for **its own embedding dim**. Projectors are
not interchangeable. A mismatch aborts with `mismatch between text model (n_embd=X) and
mmproj (n_embd=Y)` — and only on the **first image request**, not at load, because
llama-swap spawns the subprocess on demand.

| model | n_embd | projector |
|---|---|---|
| ~~qwen3.6-35b~~ *(weights and projector deleted 2026-10-19)* | 2048 | `qwen3.6-35b-mmproj-F16.gguf` — deleted with the model; the row is kept for the n_embd history |
| tiel-coder-35b | 2048 (Ornith projector; matches — image requests run) | `tiel-coder-35b-mmproj-BF16.gguf` (CPU projector; OCR weaker than the Gemma/Qwen projectors) |
| gemma-4-26b-a4b | 2816 | `mmproj-F16.gguf` (from the `gemma-4-26B-A4B-it-qat-GGUF` repo) |
| gemma-4-26b *(retired)* | 2816 | `gemma-4-26b-mmproj-F16.gguf` |
| gemma-4-12b *(retired)* | 3840 | `gemma-4-12b-mmproj-F16.gguf` |
| gemma-4-e4b | — | `gemma-4-e4b-qat-mmproj-F16.gguf` (qat), `gemma-4-e4b-mmproj-F16.gguf` (non-qat) |

Adding one: read the GGUF `*.embedding_length`, then fetch `mmproj-F16.gguf` from *that
exact model's* Unsloth repo. Never reuse another size's projector.

## Splitting a model across both GPUs with Vulkan — tested, rejected (2026-08-05)

The intuition is compelling and will be proposed again. `--n-cpu-moe` makes the *CPU* do
the expert gather; the laptop also has an Arc iGPU, so use it instead.

**It is mechanically possible and RPC is not needed** — one Vulkan process drives both
GPUs. (Neither `:cuda` nor `:intel` ships `rpc-server`, `libggml-rpc.so` or `--rpc`, so
the RPC route would have meant building both sides.)

```bash
podman run --rm --device /dev/dri --device nvidia.com/gpu=all \
  --security-opt label=disable --group-add 105 --group-add 39 \
  --entrypoint /app/llama-server ghcr.io/mostlygeek/llama-swap:vulkan --list-devices
#   Vulkan0: Intel(R) Graphics (ARL)          (47779 MiB, 30480 MiB free)
#   Vulkan1: NVIDIA GeForce RTX 5070 Laptop   (8151 MiB,  6718 MiB free)
```

- **`--security-opt label=disable` is mandatory.** CDI injects the NVIDIA Vulkan ICD at
  `/etc/vulkan/icd.d/`, but SELinux blocks the driver it points at and **only the Arc
  enumerates**. Tell-tale: `Could not get 'vkCreateInstance' via
  'vk_icdGetInstanceProcAddr' for /usr/lib64/libGLX_nvidia.so.0`.
- **`--tensor-split` is the wrong tool for MoE** — it divides *layers*, putting half the
  attention and KV on the Arc. The MoE-correct split is
  `-dev Vulkan1,Vulkan0 -sm layer -ts 1,0 -mg 0 -ngl 99 -ot 'ffn_.*_exps=Vulkan0'`.
- **`-sm none` fails**: it deactivates the Arc backend and the load aborts with
  `pre-allocated tensor (blk.0.ffn_down_exps.weight) in a buffer (Vulkan0) that cannot run
  the operation (NONE)`. Both devices must stay active; `-ts 1,0` keeps layers on the dGPU.

Placement worked exactly as designed — dGPU held only 2505 MiB, ~19.6 GB of experts on the
Arc. The measurement (UD-Q4_K_M, 8665-token prefill, warm):

| config | prefill | decode |
|---|---|---|
| CUDA dGPU + CPU experts | **425 t/s** | **29.3 t/s** |
| Vulkan dGPU + CPU experts *(diagnostic)* | 224.8 t/s | 9.67 t/s |
| Vulkan dGPU + **Arc** experts | 135.5 t/s | 12.00 t/s |

```
CUDA -> Vulkan   (expert device held at CPU)   prefill -47%   decode -67%
CPU  -> Arc      (backend held at Vulkan)      prefill -40%   decode +24%
```

**The Arc really does beat the CPU at expert gather (+24% decode).** But Vulkan costs 67%
of decode first, so it nets to 12.0 vs 29.3 — 2.4x slower than doing nothing. The Arc also
*hurts* prefill, consistent with its known weakness at expert gathers.

Two structural reasons it was never going to pay:

- **The Arc is not a second memory pool.** Its "47779 MiB" is system RAM on the same
  LPDDR5x bus the CPU uses. It adds a compute unit, not bandwidth.
- **CUDA is worth more than the iGPU**, and any dual-GPU scheme here must go through
  Vulkan because CUDA cannot see the Intel device — so it pays -67% before it starts.

**The diagnostic row is the lesson.** Comparing only the incumbent against the proposal
changes backend *and* expert device at once and cannot say why the number moved. Always
include the config that varies one.

**Memory trap:** the Arc allocates against `MemFree`, not `MemAvailable`. Holding ~19.6 GB
of experts there drove the host to 529 MiB free with zram swap full, and **the whole
llama-swap stack was killed**. Tear down test containers before diagnosing a "hang".

## MTP — the single biggest win on this tier (2026-08-06)

**MTP is supported and is now the default.** The old note here ("no MTP support, no `--mtp`
flag") was true when written and is wrong now: llama.cpp merged MTP in PR #22673 and
b10276 exposes `--spec-type draft-mtp`. For Qwen3.6 the MTP head ships **inside the same
GGUF** (`MTP-UD-Q4_K_M` is 22.66 GB vs 22.13 GB plain, a ~505 MiB head), so **no
`--model-draft` is needed** — that flag is only for Gemma-style separate heads.

**Counter-example (2026-10-17, model since retired): a model with no draft head at all beat
the MTP incumbent.** `lfm2.5-24b` reached **37.3 t/s deep** against `qwen3.6-35b`'s 34.6
*with MTP enabled* — see [LFM2.5-24B-A2B on RTX 5070 8GB](#lfm25-24b-a2b-on-rtx-5070-8gb--retired-2026-10-18).
MTP is the biggest win **available to a given model**, not a precondition for a fast tier.
The current main model does carry a head (252 MB): see
[Gemma 4 26B-A4B](#gemma-4-26b-a4b-on-rtx-5070-8gb--the-main-agent-model-2026-10-18) for its
n-max sweep.

Measured against the no-MTP control (same file, no `--spec-type`), same session, 3 rounds:

| context | control deep | MTP deep | gain |
|---|---|---|---|
| ~6.5K | 29.7-31.2 | **46.9** | **1.53x** |
| ~58K | 15.6 | **40.4** | **2.59x** |

**The gain grows with context, and deep decode exceeds shallow** (47.6 deep vs 42.8
shallow) — the reverse of the control's normal 35.3 → 29.7 decay.

**The mechanism is measured, not assumed: draft acceptance rises with context.**
`llmbench` reports it per depth (`acc s/d`), and it is stable across quants and runs:

| depth | acceptance |
|---|---|
| shallow (~0 ctx) | **56-65%** |
| deep (~6.5K ctx) | **77-78%** |

An established context makes continuations more predictable, so more drafted tokens
survive verification. MTP is therefore strongest exactly where this stack was weakest.
*(An earlier revision of this file cited "80.1%" as evidence for this — that was a single
sample from a 27-token prompt, i.e. the shallow case, and could not support a claim about
depth. The conclusion held; the evidence did not.)*

### Why the published MoE numbers understate this machine badly

Community MoE figures are 1.17x (RTX PRO 6000) to 1.40x (Strix Halo) because a
fully-GPU-resident A3B reads ~3 GB of experts per token and is already at its
memory-bandwidth ceiling — no slack for MTP to exploit. **That does not describe this
box.** With `--n-cpu-moe 34` the same CPU-resident experts sustain ~450 t/s in prefill and
~31 t/s in batch-1 decode — a 14x gap. The CPU expert path is **not** read-bandwidth
saturated at batch 1; it is latency/sync-bound (the thread sweep below reaches the same
conclusion independently). Batch-2 verification therefore costs almost nothing extra, and
MTP collects the difference.

**The predicted prefill disaster did not happen.** The PR reports prompt processing at
0.51x from D2H embedding transfers, which on paper made MTP a net loss for prefill-heavy
agent turns. Measured here: **413 → 403 t/s, within session noise.** The D2H cost is
roughly fixed per batch; the PR measured it against a 1315 t/s baseline where it dominated.
Against a 413 t/s baseline already gated by the CPU expert gather, it disappears. **A
published regression measured in a different bottleneck regime does not transfer.**

### `--spec-draft-n-max 3` is not lossless on this build — use 2

MTP should be mathematically lossless. At `n-max 2` it is: `quality` 4/4 with
byte-identical answers to the control. At `n-max 3` it **reproducibly** drives
`terse_title` into a 4172-char reasoning loop and returns empty (`finish: length`), scoring
3/4 — identical `reasoning_chars` across three runs, so deterministic, not sampling noise.
Isolated cleanly: `ubatch 2048` and `--load-mode none` both score 4/4; only `n-max 3` fails.

This corroborates upstream issue #23230, where `n-max 3` regressed 10-15% on recent builds
while `n-max 2` lost ~5%. Two unrelated symptoms on the same parameter: **treat `n-max 3`
as suspect on b10276.** It bought ~2 t/s, which the other levers supply anyway.

MTP forces `--parallel 1` (already the case) — see
[Parallel subagents](#parallel-subagents--analysed-not-measured-2026-08-09) for what that
costs. Re-check `n-max 3` after a llama.cpp upgrade.

## Parallel subagents — analysed, not measured (2026-08-09)

**Nothing in this section was benchmarked.** It exists so the question can be picked up
later without re-deriving it. Every t/s figure here is *cited from tables above*, not
re-measured. Treat the conclusion as a designed experiment, not a result.

The motivating want: Hermes runs subagents, `~/.hermes/config.yaml` sets
`delegation.max_concurrent_children: 3`, so `--parallel 3` looks obviously right.

### It is blocked: MTP and multi-slot are mutually exclusive

`--spec-type draft-mtp` **hard-errors** on multi-slot —
`MTP currently supports only n_parallel=1; got 4` (llama.cpp PR #22673). llama-swap
surfaces this as `upstream command exited prematurely`, which reads like an OOM and is not.

The maintainer on the same PR: *batching with MTP enabled using a recurrent model (i.e.
Qwen3.x) is currently not optimized, so you won't benefit from parallel processing on a
single machine in that case.* **So the non-MTP multi-slot path is unproven on this
architecture too** — dropping MTP is necessary but may not be sufficient.

### What is actually being traded

| | MTP + `--parallel 1` (current) | no-MTP + `--parallel 3 --kv-unified` |
|---|---|---|
| deep decode @6.5K | **46.8-47.6 t/s** | ~29.7-31.2 t/s |
| deep decode @58K | **40.4 t/s** | ~15.6 t/s |
| concurrency | 1 — children serialize | 3 |
| VRAM | 7275 MiB | ~6100 MiB (**~1.1 GB freed**) |

A 3-child fan-out costs `3 × T` serially; in parallel each child runs at ~0.4-0.6x but all
three overlap. **Whether that nets out is empirical and nothing here answers it.** Note the
loss is worst exactly where agent turns live — deep context — because that is where MTP's
draft acceptance is highest (77-78%).

### Two constraints any future attempt must respect

1. **`--ctx-size` is split across slots unless `-kvu` is set.** `131072` with `--parallel 3`
   and no `--kv-unified` gives ~43K per slot, and Hermes pins `server-qwen3.8-27b` at `131072`
   (see [Hermes wiring](#hermes-wiring-hermesconfigyaml)) — it would overrun immediately.
   **`--kv-unified` is mandatory in the parallel variant, not optional.** The default is
   *"enabled if number of slots is auto"*, so setting `--parallel N` explicitly silently
   turns it off. This trap is real and the suggestion that surfaced it was correct.
2. **Per-sequence recurrent state ×3, cost unknown.** 30 of 40 layers are SSM/GDN blocks
   whose state is allocated per sequence, and this has never been measured on this box. The
   ~1.1 GB freed by dropping MTP is what has to pay for it. **If a parallel variant fails to
   load at 128K, that is the finding** — record it, do not just lower `--ctx-size` and
   move on.

### `--kv-unified` does not buy shared prefixes on this model

Cross-slot prefix adoption (metadata-only `llama_memory_seq_cp`, one slot's cached prefix
adopted by another) is **gated off automatically on hybrid-GDN models**, which `qwen3.6-35b`
is (`full_attention_interval: 4`). Unified KV here gives a shared *pool* the slots draw from
dynamically — genuinely the right shape for bursty subagents — but **not** shared *prefixes*.
Do not budget for the second effect. `-sps/--slot-prompt-similarity` (default 0.10) is
likewise meaningless at one slot and only worth tuning inside a parallel variant.

### The experiment, if it is ever run

`~/Projects/llm-benchmarking/concurrent.py` already does exactly this — `--conc-levels`,
per-level throughput and p99 TTFT, and a `longctx` test that builds a ~15K shared prompt.
Free the GPU first (`curl -s -X POST 127.0.0.1:8081/api/models/unload`), then three
temporary llama-swap entries with `--n-cpu-moe 35 --ubatch-size 1024` pinned so only the
intended variable moves:

| entry | change from today |
|---|---|
| `q35-mtp-serial` | none — the control |
| `q35-par3` | drop `--spec-type draft-mtp --spec-draft-n-max 2`; add `--parallel 3 --kv-unified` |
| `q35-par3-tuned` | `q35-par3` + `-sps 0.5 -cram 10240 --cache-idle-slots` |

```bash
cd ~/Projects/llm-benchmarking
./concurrent.py --models q35-mtp-serial q35-par3 q35-par3-tuned \
  --endpoint http://localhost:8081/v1 \
  --tests longctx tools --conc-levels 1 3 --requests 12 --json ~/bench-par3.json
```

Record per variant: aggregate t/s at conc=3, p99 TTFT, VRAM at load, peak RSS, and whether
it loads at all.

**Decision rule:** a parallel variant wins only if conc=3 wall-clock beats the serial
control **and** single-request deep decode has not made the interactive orchestrator turn
visibly worse. Both conditions, not either.

**Harness caveat — fix before trusting the number.** `concurrent.py::_longctx_prompt()`
sends a **byte-identical** prompt to all concurrent requests, which flatters any
prefix-sharing path. Give each request a distinct suffix first. Same class of trap as
[repeated identical prompts hitting the prompt cache](#reading-its-output-against-this-stack).

### If serial wins

Lower `delegation.max_concurrent_children` to 1 and stop pretending. Routing children to a
second tier is then separate work — and note the *measured* result that delegation on
`server-qwen3.8-27b` beats the iGPU **33.6s vs 2m05.8s**, because subagent cost is prefill-dominated
and that is where the iGPU is weakest. A second tier is not an obvious win either.

## The tiny tier (Arc iGPU)

**LFM3 was tested as the small-aux model, then demoted on 2026-12-04.**
`lfm3-omni-2b` stays available on request at Q8_0 (`LFM3-Omni-2B-Q8_0.gguf`, 1.85 GB)
with `mmproj-LFM3-Omni-2B-Q8_0.gguf` (507 MB), 32K context, f16 KV, flash attention,
`--reasoning off --temp 0`, `ttl: 600` in `igpu_ondemand`. `embeddinggemma-2` is the
only startup-preloaded resident model (`igpu`, `ttl: 0`); gemma is on request beside LFM3.
Verified after restart: embeddings loaded, gemma and LFM3 unloaded. The five small roles
(`vision`, `title_generation`, `memory_query_rewrite`, `tts_audio_tags`,
`profile_describer`) now go to `hy4-flash` through Hermes's built-in `opencode-go`
provider, both in the default profile and `inext`; LFM3 and gemma remain available on
request with no Hermes role pinned to them.

`llmbench.py --tests all --rounds 3` at 32K context, direct :8082 (2026-12-04):
thinking off, approval `APPROVE`, tools 4/4, quality 4/4, vision yes, longctx
found at 30,269 tokens (1,537 t/s prefill). A cold single-round perf at 30,225
prompt tokens measured 1,778 t/s prefill, 34.0 t/s decode and 27.6 t/s deep.
Repeated prompts hit the server cache (later rounds report only 2,048 tokens),
so round 1 of the cold run is the prefill number. No same-run gemma comparison,
so these are absolute numbers only.

**`gemma-4-e2b` served background tasks** — Q4_K_M, 64K, `--ubatch-size
2048`, **`f16` KV**, **no MTP**, `--reasoning off`. It is the only vision model on this tier
and the fallback for `server-qwen3.8-27b` vision requests.

Validated 2026-08-06: **713 t/s prefill, 17.4 shallow, 14.4 deep**, `tools` 4/4,
`quality` 4/4, thinking **off** (0 reasoning chars), **approval PASS**, vision `Red`,
needle found at 53,567 tokens.

### MTP is a LOSS here — the exact inverse of the dGPU (2026-08-06)

MTP is the single biggest win on the dGPU. On the iGPU it **must not be enabled**. Both
Gemma heads load and run correctly on SYCL (`gemma4-assistant` works — that was not
guaranteed; the upstream PR reported garbage output on Vulkan), so this is a performance
verdict, not a compatibility one.

Six arms, one session, 2 rounds, `--ubatch-size` as noted:

| arm | prefill | shallow | **deep** | accept s/d |
|---|---|---|---|---|
| **`gemma-4-e2b` no MTP, ub2048** | **704 t/s** | 17.1 | **14.3** | — |
| `gemma-4-e2b` no MTP, ub1024 | 672 t/s | 16.8 | **14.3** | — |
| `gemma-4-e2b` +MTP, ub2048 | 726 t/s | 18.3 | 12.2 | 37%/41% |
| `gemma-4-e2b` +MTP, ub1024 | 695 t/s | 18.6 | 11.5 | 39%/**29%** |
| `gemma-4-e4b` no MTP, ub1024 | 481 t/s | 11.3 | 10.1 | — |
| `gemma-4-e4b` +MTP, ub1024 | 473 t/s | 13.4 | 9.8 | 39%/38% |
| `gemma-4-e4b` +MTP, ub2048 | 504 t/s | 13.7 | 8.9 | 38%/38% |

**MTP improves shallow and destroys deep.** E2B: shallow 17.8 → 18.6 (+4%), deep 15.3 →
11.5 (**-25%**). `decode` is the number every online benchmark quotes; `deep` is what an
agent turn does. **Judging this on shallow would have shipped a 25% regression.**

**Why it inverts.** The dGPU win comes from CPU-offloaded experts being latency/sync-bound
with ~14x batching headroom, and from acceptance *rising* with context (56-65% → 77-78%).
The iGPU is fully GPU-resident and **bandwidth-bound** — there is no batching slack for
verification to exploit. Acceptance is only ~40%, and on E2B it *falls* with depth
(39% → 29%), the opposite of the dGPU. Verification costs more than drafting saves.

**Same lever, opposite sign, for a reason already in this file.** Do not "fix" the iGPU by
copying the dGPU's MTP flags.

*Caveat worth knowing before re-testing:* these heads are `Q4_0` (59 MB) where the 26B's is
`Q8_0` (462 MB). A higher-precision drafter would raise acceptance. It would have to more
than double it to overcome a 25% deep deficit, so this was not pursued.

### E2B beats E4B on every axis — E4B was removed (2026-08-06)

**704 vs 481 t/s prefill, 14.3 vs 10.1 deep** — the smaller model wins by ~45% prefill and
~42% deep. At 53K context the gap widens: **443 vs 322 t/s** (121s vs 166s to ingest).
Consistent with the older "prefer dense at the small end" note: the E-series MoE expert
gathers are inefficient on this device, and E4B has more of them.

**`gemma-4-e4b` is gone — config, weights, projector and MTP head all deleted (2026-08-06).**
It was capable (4/4 tools, 4/4 quality, vision, needle at 53K, approval PASS) but strictly
slower than E2B on every axis while serving no role E2B did not already fill. **Its numbers
are kept in the table above precisely so it is not re-evaluated from scratch** — if it is
ever wanted back, re-download `gemma-4-E4B-it-Q4_K_M.gguf` plus `gemma-4-e4b-mmproj-F16.gguf`.

`mtp-gemma-4-E2B-it-Q4_0.gguf` (57 MB) is retained but **unreferenced** — MTP is rejected on
this tier, so it exists only to make a re-test cheap if a future llama.cpp changes the
verdict.

### `--ubatch-size 2048` is fine now — the old sweep is superseded

The old note here read *"128 → 104 t/s, 512 → 126, **1024 → 146 (best)**, 2048 → 136
(regresses)"*. **That no longer reproduces.** Re-measured 2026-08-06 without MTP, 3 rounds:

| ubatch | prefill | shallow | **deep** |
|---|---|---|---|
| 1024 | 672 t/s | 16.8 | **14.3** |
| **2048** | **704 t/s** | 17.1 | **14.3** |

Absolute prefill is ~5x the old sweep (146 → ~700), so the old numbers were measured on a
build and config that no longer exist. 2048 wins prefill in every round; deep is identical.
The margin is small and the 1024 arm shows a warm-up trend, so **treat this as a tie that
2048 wins on a tiebreak**, not a large effect.

### `f16` KV beats `q8_0` — take it for precision, not for speed

Prompted by [an Intel Arc benchmark write-up](https://jonathanmann.tech/blog/intel-arc-b70-llama-cpp-benchmarks/)
claiming f16 KV is right on Arc. Measured on the promoted config, 3 rounds:

| KV | prefill | shallow | **deep** | 53K needle |
|---|---|---|---|---|
| `q8_0` | 715 t/s | 17.0 | 14.4 | found, 464 t/s |
| **`f16`** | 727 t/s | 17.7 | **15.0** | found, 463 t/s |

**The speed claim does not survive scrutiny: +4% deep is inside noise.** f16's three deep
rounds were 15.0 / 15.3 / **13.3** — the last below every q8_0 round. At 53K the two are
identical.

**It is promoted anyway, on precision.** f16 KV is never worse, is strictly higher precision
at depth, and its 2x KV cost is *system RAM* on this tier, where 34 GB is free. Free upside
with a real quality argument beats a speed claim that does not replicate.

### Context scaling — this tier is much better than it used to be

The old table (6.5K → 558 t/s, 19K → 252, 50K → **485s to ingest**) was `qwen3.5-2b` (retired) on an
old build. `gemma-4-e2b` today: **53,567-token needle prefilled at 464 t/s in 115s**, found.
Still slower than the dGPU, but "485s to ingest 50K" is no longer the right mental model.

### Vision lives HERE now — the old "no vision" note was inverted

This section previously said *"Vision is absent because `local-vision` resolves to the
dGPU's far better model. The tier correctly rejects images."* **Both halves are now wrong.**
Since 2026-08-06 the dGPU runs `--no-mmproj` and **`server-qwen3.8-27b` falls back to
`gemma-4-e2b` on this tier** — with `gemma-4-e4b` as its fallback (removed 2026-08-06).
Both carry projectors.

### Reasoning stays off — unchanged and still load-bearing

| configuration | completion tokens | reasoning leaked into `content`? |
|---|---|---|
| default (thinking on) | 302 (~40s) | no — but ~290 wasted |
| `--reasoning-budget 0` | 358 | **YES** |
| **`--reasoning off`** | **101-111 (~17s)** | no |

1. **`--reasoning-budget 0` is not an off switch.** It suppresses thought-tag *parsing*
   only — the model still reasons and the trace lands in `content`, so titles come back as
   `"Thinking Process:\n\n1. **Analyze the conversation**..."`. It measured *worse* than
   leaving thinking on.
2. **Per-request `reasoning_effort` was being dropped by LiteLLM — fixed 2026-08-24.**
   Sent straight to llama-server it works (108 tokens, zero reasoning); through the
   gateway it was **silently dropped** by `drop_params: true` (310 tokens, full reasoning,
   no warning). The cause was a missing `allowed_openai_params: ["reasoning_effort"]`, not
   a LiteLLM limitation — see [LiteLLM](#litellm). On *this* tier reasoning is still off at
   the server and the allowlist is deliberately **not** applied (see that section for why),
   so the conclusion below is unchanged for `gemma-4-e2b`.
3. **Unsloth's docs are wrong** about the Qwen3.5 Small series defaulting to reasoning off.
4. **`presence_penalty` 1.5-2.0 (Unsloth's recommendation) destabilises short factual
   output.** At temp 0.7 + pp 1.5 a 2B answered "17 times 4" as **56**; at temp 0, 68.
   The config uses 0.5.

**`--reasoning off` is a correctness requirement, not a speed tweak** — `gemma-4-e2b` backs
Hermes' `_smart_approve`, which sends `max_tokens=16` and expects one word. A thinking model
spends the whole budget reasoning and returns empty.

Caveat: `--reasoning off` removes reasoning waste, not verbosity. A vague prompt still
rambles to the cap; a well-specified one ("Reply with ONLY the title") answers in ~8 tokens.

**Re-proposed for the dGPU on 2026-08-09, rejected then, and now viable (2026-08-24).**
The pitch: subagent work (grep, read a file, decide yes/no) does not need a reasoning
trace, so let the child run without one. Both original mechanisms were bad — a second
llama-swap entry at `--reasoning-budget 0` (**point 1**: measured *worse* than thinking
on, trace leaks into `content`), or per-request params (**point 2**: silently dropped by
LiteLLM). Point 2 is now fixed by `allowed_openai_params` (see [LiteLLM](#litellm)), and
the right mechanism turns out to be neither of those: **top-level `reasoning_effort:
"none"`**, which llama.cpp handles by setting `enable_thinking = false` and erasing the
template kwarg (`tools/server/server-common.cpp`) — a real off switch with none of
`--reasoning-budget 0`'s leakage.

Crucially it costs **nothing**: same model, same instance, no swap. The old blocker was
that any "different reasoning config" meant a second llama-swap entry and a full
**22.66 GB no-mmap reload** on every orchestrator↔subagent switch. A request field has no
such cost. This is what `auxiliary.approval.reasoning_effort: none` now exploits — see
[Hermes wiring](#hermes-wiring-hermesconfigyaml).

`--chat-template-kwargs '{"enable_thinking":false}'` remains an untested alternative and
is no longer worth testing: it needs a second entry, and the request field does not.

## Embeddings

`embeddinggemma-2` = `embeddinggemma-2-Q8_0.gguf`, embedded Gemma 2 architecture, `--pooling mean`, ctx 8192.

- **`--pooling mean`.** The embeddinggemma-2 model uses mean pooling over token embeddings.
- **`--ubatch-size` must be ≥ the longest input.** With pooling the whole sequence must fit
  one ubatch, so it is pinned to `--ctx-size` (8192).

**Embeddings only** — this server cannot serve `/v1/chat/completions`.

## Per-device notes

**Intel iGPU (Arc)** — SYCL via the upstream-tracking `:intel` image. `embeddinggemma-2` is
preloaded at startup (`hooks.on_startup.preload`) and resident (`ttl: 0`); LFM3 and
`gemma-4-e2b` are on request (`igpu_ondemand`, `ttl: 600`, ~3.4 GiB and ~3.5 GB while
loaded). Neither carries a Hermes role; the five small roles use `hy4-flash` (OpenCode
Go). See [The tiny tier](#the-tiny-tier-arc-igpu).

- **Cold-start:** the `intel_sycl_cache` volume (`/root/.cache`) persists the SYCL/Level-Zero
  JIT kernel cache. Without it every recreate recompiles all kernels — measured **4m32s**
  for the first request vs 18s warm. Client timeouts are usually shorter than that, so the
  first request after `up` can look like total failure (200 response, 0-byte body) while
  the backend is fine.
- **`--help` crashes without a GPU device** (SYCL init failure). Read flag docs from `:cuda`.
- **Memory:** reports free memory tracking host `MemFree`, not reclaimable `MemAvailable`.
  Check `free -h` before lowering ubatch.
- **ubatch and KV were re-measured on 2026-08-06** — see the tiny-tier section. The old
  sweep (peaking at 146 t/s, "2048 regresses") no longer reproduces; prefill is now ~700 t/s
  and 2048 is fine. KV moved `q8_0` → `f16`.
- **Bandwidth-bound, and that is why MTP loses here.** The device has no batching slack for
  speculative verification to exploit — the opposite of the CPU-offloaded dGPU.

**Intel iGPU — whisper ASR retired (2026-12-04).** Port 8083 is `whisper_cpp` (see
[Whisper STT — whisper.cpp](#whisper-stt--whispercpp-2026-12-04)). The locally built
whisper-pro-asr stack is retired with it: `ai/Whisper-Pro-ASR` (submodule),
`ai/Containerfile.whisper_intel` (4.7 GB, iGPU large-v3-turbo + OpenVINO IR + CPU
WhisperX/PyAnnote), `ai/Containerfile.whisper_nvidia` (10.9 GB, CUDA large-v3 fp16 + GPU
diarization), `ai/whisper.yml`, `ai/whisper.env` (`DIARIZATION_HF_TOKEN`) and the
`whisper_model_cache` / `whisper-openvino` weights. Git history retains all of it; do not
rebuild it. The iGPU measured 4.4 s per 60 s clip and the 5070 Laptop measured 8:41 for a
37-minute file with diarization — those are history, not a current option.

**Intel SYCL whisper.cpp was evaluated and rejected (2026-12-04).**
`ghcr.io/ggml-org/whisper.cpp:main-intel` on the Arc measured ~21.9 s per 60 s clip (the
SYCL-CPU path 21.95 s) against 18.5 s for the plain CPU build, and segfaulted intermittently.
Its 9.78 GB image and cache volume were deleted. Do not reintroduce the SYCL image for STT.

The iGPU and NPU share the LPDDR5x bus with the CPU — running both concurrently slows
both. **They are not independent throughput adders.**

## Whisper STT — whisper.cpp (2026-12-04)

**Why the swap.** whisper-pro-asr meant two locally built images (4.7 GB Intel, 10.9 GB
NVIDIA), a submodule, an OpenVINO IR, a pyannote HF token and a per-machine profile dance
for a service with one endpoint. whisper.cpp is one off-the-shelf image
(`ghcr.io/ggml-org/whisper.cpp:main`, **1.15 GB**), one GGUF, no token, no build. STT is a
latency-tolerant background task, so the CPU's **18.5-20.6 s per 60 s clip** is enough, and
it removes the GPU-residency conflict on every machine — including the desktop's
`server_work`, where the 5070 Ti was withheld from the LLM for whisper.

| | |
|---|---|
| service / profiles | `whisper_cpp` in `ai/compose.yml` — `laptop`, `server_home`, `server_work` (default STT); LFM3 transcription via `llama_swap_intel` on the laptop only |
| image | `ghcr.io/ggml-org/whisper.cpp:main` (1.15 GB) |
| container / port | `whisper_cpp`, host 8083 → container 9090 |
| model | `${LLAMA_MODELS_DIR}/whisper/ggml-large-v3-turbo.bin` (1.62 GB), `:z,ro` at `/models` |
| threads | `-t 8` |

**Measured (Core Ultra 9 285H, CPU, warm):** **18.5-20.6 s per 60 s clip** over 3 rounds;
**171 s for a 10-minute clip** (~17 s per minute of audio); `-t 4` ~30 s; `-t 16` regresses.
8 threads is the tuning point on this hybrid P/E part. **Affinity was measured and rejected
(2026-12-04).** Rootless podman `--cpuset-cpus` (compose `cpuset:`) fails here — the cpuset
controller is not delegated to the user slice (`controller 'cpuset' is not available under
... user.slice`). `GOMP_CPU_AFFINITY=0-5` with `-t 6` measured **24.5 s** mean over 3 rounds
(vs 19.3 s unpinned `-t 8`), and in-container `taskset -c 0-7 -t 8` **25.4 s** /
`taskset -c 0-5 -t 6` **27.2 s** warm (first, cold round 83.8 s). Pinning costs 25-40% here;
keep `-t 8` with no affinity in the service.

**The request path is composed from two flags.** `--request-path /v1/audio` plus
`--inference-path /transcriptions` puts the API on `POST /v1/audio/transcriptions`, the
shape OpenAI clients and LiteLLM expect. Health rides the request path too:
`GET /v1/audio/health` returns `{"status":"ok"}`; the bare `/health` is a **404**, so a
probe written for llama-server looks like a dead service. `--convert` lets the server take
compressed input (mp3 and friends) through ffmpeg inside the image.

**ENTRYPOINT pitfall.** This image's `ENTRYPOINT` is `bash -c`, so the compose `command`
must be a **one-element list** holding the whole invocation:
`command: ["exec whisper-server -t 8 -m /models/… --port 9090 …"]`. A conventional
multi-element list makes bash run only its first token and silently drop the model path and
flags. `exec` keeps `whisper-server` as PID 1 so signals reach it.

**LiteLLM wiring (updated 2026-12-04).** `whisper`, `lfm3-transcribe`, `gemma-4-e2b`,
`lfm3-omni-2b` and laptop `inkling-2-mini-iq3_s` were removed from both gateway configs and
their fallback chains. Both gateways now carry only `qwen3.8-flash-next`, `hy4-flash`,
`deepseek-v4.1-flash`, `embeddinggemma-2` and `gemini-embedding-2`. Hermes STT calls
`:8083/v1` directly (model `whisper`, keyless local URL); `stt.openai.api_key` was removed
from both profiles. `podman restart litellm` after a yaml edit, as always.

**`gemma-4-e2b` as STT — evaluated, not wired.** Gemma audio stayed a curiosity: 30 s
per clip, worse WER on non-clean audio, OGG/Opus/m4a rejected, event-shaped transcription
response, no Gemma `/v1/realtime`.

**LFM3-Omni-2B as STT — evaluated 2026-12-04, NOT the default.** Q8_0 + Q8 projector,
loaded on request in llama-swap. Direct `POST /v1/audio/transcriptions` returns an
event-shaped `transcript.text.done` body; LiteLLM's `response_format: json` converts it to
OpenAI `{"text":...}` in the `lfm3-transcribe` deployment. Through that route:
`jfk.wav` 0% WER in 1.5 s (whisper 5.7 s), 48 s synthetic clip 7.3% WER in 6.3 s
(whisper 4.0% in 12.6 s); WAV/MP3/stereo-48k accepted, M4A/Opus rejected. Realtime
`ws://.../v1/realtime?intent=transcription` streamed word deltas and a complete JFK
transcript. **But long files fail:** a 3 min clip produced 411 words / ~37% WER against
whisper-cpp's 563 words / ~9%; a 10 min clip produced 257 words / ~93% WER in 20 s
against whisper-cpp's 1,866 words / ~8% in 198 s. Chunking 10 min into 20 x 30 s calls
recovered 1,838 words / ~14% in 79 s, but Hermes' STT path has no chunking shim.
Therefore `whisper` stays on `whisper_cpp` (Hermes calls `:8083/v1` directly since 2026-12-04);
`lfm3-transcribe` and its `→ whisper` fallback were removed from LiteLLM that day, though LFM3
is still loadable on request in llama-swap. Key points: `Knowledge_Nest/Agent/Configuration/STT.md`;
full research note: `/var/home/dmitrii/Documents/Knowledge_Nest/Agent/Research/2026-12-04 LFM3-Omni-2B vs whisper.md`.

`podman restart litellm` after a config edit, as always.

**No diarization.** whisper.cpp has no speaker labelling and nothing in this stack adds it.
Long media that needs speakers belongs to Hermes's sherpa-onnx engine. Do not describe this
service as diarizing.

**Weights are not fetched at runtime.** The mount is read-only, so a missing file yields a
container that starts and then fails each transcription. Download with upstream's
`models/download-ggml-model.sh large-v3-turbo` and put `ggml-large-v3-turbo.bin` in
`$LLAMA_MODELS_DIR/whisper/`. The `:main` tag tracks upstream, so a pull can change the
image underneath you — pin by digest if that matters.

## llama.cpp build facts

The images (`:rocm`, `:cuda`, `:intel`, `:vulkan`) track upstream and agree on:

- `--jinja` is **enabled by default** — do not add it.
- `--flash-attn` needs an explicit value: `--flash-attn on`.
- Qwen 3.6 works out of the box; the "build from source for Qwen3.6 rope" advice does not
  apply.
- `--mlock` / `--no-mmap` / `--direct-io` are **deprecated** in favour of
  `-lm, --load-mode {none,mmap,mlock,mmap+mlock,dio}`.
- Available and used: `--cache-reuse`, `--batch-size`/`--ubatch-size`, `--cache-type-k/v`,
  `--n-cpu-moe`, `-ot/--override-tensor`, `--threads`/`--cpu-range`/`--cpu-strict`,
  `--reasoning`, `--pooling`, `--embedding`, `--spec-type`, `--spec-draft-n-max`,
  `--load-mode`, `--no-mmproj`, `--no-mmproj-offload` (verified present on `:cuda`,
  2026-10-18: keeps `--mmproj` loaded but runs the projector's weights and encoder on the
  CPU — the vision-capable way to free VRAM, see the qwen3.6-35b entry).
- **Available, not used, verified present on `:cuda` 2026-08-09** (`podman exec
  llama_swap_nvidia /app/llama-server --help`): `-kvu/--kv-unified`, `-cram/--cache-ram`
  (default **8192** MiB), `--cache-idle-slots` (default enabled, **requires cache-ram**),
  `-ctxcp/--ctx-checkpoints`, `-cms/--checkpoint-min-step`, `-sps/--slot-prompt-similarity`
  (default 0.10), `-lcs`/`-lcd` lookup caches, `--reasoning-budget`,
  `--chat-template-kwargs`. `--spec-type` takes a **comma-separated list** and offers
  `ngram-simple`, `ngram-map-k`, `ngram-map-k4v`, `ngram-mod`, `ngram-cache` alongside
  `draft-mtp` — stacking n-gram lookup onto MTP is untested here and plausible for agentic
  traffic, but MTP already accepts 77-78% at depth, so the headroom is small and this build
  has form for spec-decode settings that are not lossless in practice (see `n-max 3`).
- **Two flag facts that circulating advice gets wrong.** `-ctxcp/--ctx-checkpoints`
  **already defaults to 32** on this build — "raise it above the default of 8" is stale.
  And **`-cms` is `--checkpoint-min-step` (default 8192 tokens), not `--cache-reuse`**; the
  configs' `--cache-reuse 256` is an unrelated setting. The two get conflated constantly.
- **`--fit` is a no-op for this stack — tested, rejected (2026-08-06).** It only adjusts
  arguments you left *unset*, and every config here sets `--n-gpu-layers`, `--n-cpu-moe`
  and `--ctx-size` explicitly. The loader says so outright:
  `failed to fit params to free device memory: n_gpu_layers already set by user to 99, abort`.
  Making it meaningful would mean unsetting three values a documented sweep already
  optimised. It is periodically suggested online; the same thread's OP measured 30 t/s with
  `--fit` against 40 t/s with explicit placement.
- **Log format changed at b10257**: it now emits `srv llama_server: model loaded` instead
  of the classic `llm_load_tensors` / `buffer size` / `KV self` lines. Greps for the old
  strings make a healthy server look hung.

## Hermes wiring (`~/.hermes/config.yaml`)

Direct model names only.

> **Stale on the desktop as of 2026-10-17.** Every `server-qwen3.8-27b` reference in this
> section now needs to be `qwen3.8-flash-next` (desktop, 262144 pin). The edits
> live in `~/.hermes/config.yaml` and `~/.config/opencode/opencode.json`, outside this
> repo, and are part of the deferred laptop rewiring — see
> [Strata on the desktop](#strata-on-the-desktop--promoted-2026-10-17).

> **Updated 2026-12-04:** the bullets below are the 2026-10-26 state. `gemma-4-e2b`,
> `lfm3-omni-2b` and `inkling-2-mini-iq3_s` no longer have gateway entries and no Hermes
> role points at them; the small aux roles use `hy4-flash` via opencode-go, and STT calls
> `:8083/v1` directly. `glm-5.3-flash` was also dropped from inext's pinned model list.

- `model.default: qwen3.8-flash-next`, `delegation.model: qwen3.8-flash-next` (laptop,
  2026-10-26); the desktop's default is the same name. `tiel-coder-35b` is deprecated on
  the laptop and is no longer in `litellm-config.laptop.yaml`. Since 2026-10-26 the
  `auxiliary.*` roles are split across `qwen3.8-flash-next` (remote/gateway),
  `gemma-4-e2b` (iGPU) and `beam-free` (Go cloud) — see the table below and the
  co-residency rule after it.
- `custom_providers[0].models` carries `context_length` pins for the Go models in the
  `inext` profile since 2026-11-16 (glm-5.3-flash/deepseek → 1000000, beam-free → 1048576), matching
  the gateway's advertised `max_input_tokens` on `/v1/models` (qwen → 524288,
  `gemma-4-e2b` → 32768, cached per endpoint by Hermes' local-endpoint probe).
  Model IDs are auto-discovered too (`discover_models` defaults to true).

| model | window | why |
|---|---|---|
| `qwen3.8-flash-next` | 524288 | desktop, 512K ctx (YaRN ×2) |
| `gemma-4-26b-a4b`, `gemma-4-e4b` | 131072 | laptop dGPU, 128-131K ctx; on-demand only |
| `glm-5.3-flash`, `deepseek-v4.1-flash` | 1000000 | Go's full window per OpenCode's catalog; declared in full (2026-11-16; `glm-5.3` pinned in the inext pool 2026-11-18, removed from LiteLLM 2026-11-24) |
| `beam-free` | 1048576 | Go's full window per OpenCode's catalog; declared in full (2026-11-24, replaces `mimo-v2.6-flash`) |

**The desktop window moved to 524288 with the engine (2026-11-24).** Strata serves
`CONTEXT=524288`; clients are told the window by the gateway's `/v1/models`
`max_input_tokens`, not by a Hermes-side pin (since 2026-10-26). The entry **reserves the
output cap inside that window**: `max_input_tokens: 491520` + `max_output_tokens: 32768`
= 524288, so a client that fills the advertised input and then asks for the full output
never overruns the engine (`limit.context` 524288, `limit.output` 524280).

**`delegation.max_concurrent_children: 3` is currently aspirational (2026-08-09).** Every
llama-server here is `--parallel 1`, and on `server-qwen3.8-27b` that is forced by MTP, so
children serialize regardless of what this value says. It is not harmful — Hermes queues —
but do not read it as evidence that three children run concurrently. See
[Parallel subagents](#parallel-subagents--analysed-not-measured-2026-08-09) for what it
would cost to make it true.
- `auxiliary.<task>.{provider,model,base_url,api_key,timeout}` — `base_url` set explicitly
  on every one so they cannot silently fall back to openrouter.

**Reasoning effort is a Hermes-side knob (2026-08-24).** Hermes' bundled `custom` provider
profile (`plugins/model-providers/custom/__init__.py`) emits **top-level
`reasoning_effort`** on every request to a `provider: custom` endpoint — it always has, and
the gateway was dropping it. Now that it lands, the live settings are:

| key | value | why |
|---|---|---|
| `agent.reasoning_effort` | `medium` | floor for anything without an override |
| `agent.reasoning_overrides.qwen3.8-flash-next` | `xhigh` | main turn gets the deep tier. Verified through the gateway 2026-10-26: `xhigh` and `none` both return 200 |
| `auxiliary.approval.reasoning_effort` | `none` | `max_tokens=16` must not go to reasoning |
| `auxiliary.title_generation.reasoning_effort` | `none` | one-line output, no trace needed |
| `auxiliary.compression.reasoning_effort` | `low` | on the critical path, mid-turn |

`agent.reasoning_effort` is documented upstream as "OpenRouter and Nous Portal" — that
comment is stale for `provider: custom`, which routes through the profile above instead.
Levels are limited to `xhigh`/`medium`/`low`/`none` by Qwen3.8's template even though
Hermes' `VALID_REASONING_EFFORTS` accepts `minimal`/`high`/`max`/`ultra` too.

Auxiliary tasks split on **critical path vs background**, not prompt size. Since 2026-10-22
roles are on three models:

| tier | tasks |
|---|---|
| **`qwen3.8-flash-next` (remote Strata, gateway default)** | `mcp`, `skills_hub`, `approval`*, `compression`, `kanban_decomposer`, `curator`, `monitor`, `triage_specifier`, `goal_judge` |
| **`hy4-flash` (OpenCode Go, cloud)** | `vision`, `title_generation`, `tts_audio_tags`, `memory_query_rewrite`, `profile_describer` (returned from LFM3 2026-12-04; no local GPU memory or swap) |
| **`beam-free` (Go cloud, free)** | `web_extract` — browser snapshots > 15 000 chars; free Go model at 159 t/s (TokenDyno), and a cloud aux role evicts nothing |

\*The `server-qwen3.8-27b` group moved here on 2026-10-18: those names had been pointing at
the dead `api.gusev.tech` remote since the Strata migration, so those roles were failing
outright — this is a repair, not just a re-point. `approval` and `title_generation`
are pinned to `reasoning_effort: none` per request, which is what makes the `max_tokens=16`
shape work on a thinking model; the `qwen3.8-flash-next` LiteLLM entry carries
`allowed_openai_params: ["reasoning_effort"]` — without that allowlist the param is dropped
silently and the shape returns **empty**. Verified through the gateway 2026-10-26:
`reasoning_effort: none` returns 200. On local entries `DENY`/`APPROVE` came back with
`finish: stop`, 0 reasoning chars, within 16 tokens.

**All aux roles on *local models* must be on the same model as `model.default`.** tiel was
17.2 GiB and `gemma-4-26b-a4b` is 14.25 GiB; neither pair co-resides in 8 GB, so pointing one
aux role at another dGPU model would evict the main agent and cost a full load on the next
turn. **Cloud and remote roles break this rule by design**: since 2026-10-26 the default is
`qwen3.8-flash-next` on the desktop's Strata, so the main and most aux roles touch no laptop
GPU at all; a Go model never touches it either (`web_extract` on mimo evicts nothing), and
an iGPU-resident model never evicts the main model, and a cloud aux role evicts nothing. The
rule is a GPU rule, not a topology rule; e2b has been on request, not resident, since 2026-12-04.

**Vision was on `gemma-4-e2b` from 2026-10-22 to 2026-12-04** — the iGPU tier's own vision
model, then resident at 3.5 GB so an image turn cost no dGPU swap; that role is now
`hy4-flash` (cloud), and e2b is on request only. tiel reads images (projector matches,
1831 prompt tokens, `finish: stop`) but misreads the synthetic test word deterministically
where qwen read it exactly; `gemma-4-26b-a4b` remains the better OCR model via its
GPU-resident projector if a dGPU image turn is ever worth ~15 s. The accepted edge: an e2b
vision request that fails over to mimo dies outright — Go's chat-completions models may
reject image input.

Anything the user waits on goes to `qwen3.8-flash-next`. The small local tier is back (e2b on the
iGPU) for titles/vision/TTS, and the Go cloud covers stalls. Timeouts are well above Hermes'
defaults because a timeout mid-compression drops context.

**Delegation runs on `server-qwen3.8-27b`, measured not assumed:** 33.6s vs 2m05.8s on the
iGPU. During synchronous delegation the parent is idle so the primary GPU is free anyway
and the child reuses the loaded model; each instance is `--parallel 1` so concurrent
children serialize either way; and subagent cost is prefill-dominated, where the iGPU is
weakest. The iGPU only wins for `background=true` delegation.

**`approval` MUST stay on a non-thinking model — correctness, not preference.**
`tools/approval.py::_smart_approve` sends `max_tokens=16, temperature=0` and expects one
word. On a thinking model the whole budget goes to reasoning:

| tier | result |
|---|---|
| `server-qwen3.8-27b` (thinking on) | `finish=length`, 64 chars reasoning, **content `''`** |
| `gemma-4-e2b` (`--reasoning off`) | `finish=stop`, 0 reasoning, **`APPROVE`** |
| `gemma-4-26b-a4b` + `reasoning_effort: none` (**current**) | `finish=stop`, 0 reasoning, **`APPROVE`** |

Smart approval was silently broken while it pointed at `server-qwen3.8-27b`, then kept there
by operator decision (2026-08-17). **Resolved 2026-08-24 without moving the task:**
`auxiliary.approval.reasoning_effort: none` makes the request itself non-thinking
(`enable_thinking = false` at llama-server), so `max_tokens=16` is spent on the answer.
`server-qwen3.8-27b` may now stay as the approval tier. The old rule — *never point `approval`
at a thinking model* — is superseded by *never point it at a thinking **request***; the
tier no longer matters, the effort does. Caveat unchanged: `_smart_approve` would not fire
from a `hermes -z` one-shot even with a flagged command — verify interactively, watching
`podman logs llama_swap_intel | grep -c "POST /v1/chat/completions"`.

**`memory_query_rewrite` almost certainly never fires** — only external memory providers
reference it, and `memory.provider` is empty.

**`auxiliary.web_extract` is misleadingly named.** It does not control the `web_extract`
tool (`tools/web_tools.py` makes no LLM call — it truncates at 15000 chars). It is consumed
by `tools/browser_tool.py` for browser *snapshots*, gated on
`len(snapshot_text) > 15000 and user_task`. In three realistic attempts it never fired
once. Verify with request counts before concluding a change to it did anything.

## Clients must be told the window — they will not discover it

**OpenCode hit `request (72027 tokens) exceeds the available context size (65536)` at step
12.** Root cause was *not* prompt size; it was that **nothing told the client what the window
is**, so it never compacted and simply grew until the server refused.

Two fixes, both required:

- **`ai/litellm-config.laptop.yaml` now declares `model_info.max_input_tokens`** on every
  local entry (131072 dGPU, 65536 iGPU). Before this, `/v1/models` returned no token fields
  at all and every client was guessing.
- **`~/.config/opencode/opencode.json` now sets `limit.context` / `limit.output`** per model.
  Without it OpenCode never summarises. **A bigger window alone does not fix this** — it just
  moves the failure from step 12 to roughly step 22.

**OpenCode sets reasoning effort via model/agent `options` — the key is
`reasoningEffort`, camelCase (2026-08-24).** `provider.custom.models.<id>.options` and
`agent.<name>.options` both work; the AI SDK translates `reasoningEffort` into the
top-level `reasoning_effort` body field.

**Snake_case is silently dropped.** `"options": {"reasoning_effort": "medium"}` produces
a request with no effort field at all — no error, no warning, and the model just runs at
the server default. Verified on 1.18.21 by proxying opencode through a logging forwarder:
`reasoning_effort` → absent, `reasoningEffort` → `"reasoning_effort":"medium"` on the wire.
Neither `models.<id>.request.body` nor a provider-level `options.extraBody` reaches the
body either — `options.reasoningEffort` is the only shape that works.

Agent-level overrides the model-level default, which is what replaced the old
`-xhigh`/`-low` model entries: `agent.plan.options.reasoningEffort: xhigh`,
`agent.build.options.reasoningEffort: medium`, model default `medium`. A `plan` turn
sends two requests — `xhigh` for the turn itself and `medium` for the secondary
title/summary call, which uses the model-level value. That is expected, not a bug.

The provider id must not contain a dot: the SDK derives its providerOptions key with
`provider.split(".")[0]`, so a dotted id silently drops every option
(anomalyco/opencode#23622). `custom` is fine.

**Ctrl-T cycles effort through model `variants` (2026-08-24).** `variant_cycle` is bound to
`ctrl+t` ("Cycle model variants") by default. `server-qwen3.8-27b` defines three:

```json
"variants": {
  "low":    { "reasoningEffort": "low"    },
  "medium": { "reasoningEffort": "medium" },
  "xhigh":  { "reasoningEffort": "xhigh"  }
}
```

A variant object **is** an options bag, and it is merged **last**:
`base → model.options → agent.options → variants[selected]`. So a variant always wins over
both the model default and the agent override — no need to strip the agent settings.

Cycle order is `Object.keys(variants)` then back to unset: **unset → low → medium → xhigh →
unset**. Unset is not "no effort" — it falls through to `model.options.reasoningEffort`
(`medium`), so `medium` appears twice in the cycle. Harmless; renaming or dropping the
`medium` variant removes the duplicate if it annoys. A variant named `default` is treated
specially by the picker (filtered from labels) — don't use that name.

Variants also appear in the model picker as `custom/server-qwen3.8-27b/<variant>`, but
**`opencode run -m` does not accept that suffix** — it fails with `UnknownError` /
`err_db0207f2`. Variant selection is TUI-only; for headless runs use `--agent` (or an agent
with both `model` and `variant` set, though that combination hung in testing and is not
recommended).

**Small models are deliberately absent from `opencode.json` (2026-08-24, superseded).**
`gemma-4-e2b` was removed from the opencode picker first; on 2026-10-18 it was removed from
`llama-swap-intel.yaml` and `litellm-config.laptop.yaml` as well, so the iGPU tier is now
embeddings only and there is no small chat model to pick anywhere.

**Declared output caps follow one rule (2026-08-17):** `model_info.max_output_tokens` in the
LiteLLM configs (`litellm-config.laptop.yaml`, `litellm-config.desktop.yaml`) and
`limit.output` in `opencode.json` are **32K (32768) for models with a 128K window, 16K
(16384) for models with a 64K window**. Apply it to any new entry. The per-request cap
Hermes sends is separate and currently unpinned.

**Go entries follow the vendor catalog, not the heuristic (2026-11-16):** `litellm-config.laptop.yaml`
declares the published OpenCode Go limits — `deepseek-v4.1-flash` 1000000/384000,
`glm-5.3-flash` 1000000/131072, `beam-free` 1048576/131072 (opencode.ai data pages,
corroborated by `models.dev/api.json` provider `opencode-go`; `glm-5.3` and
`mimo-v2.6-flash` removed 2026-11-24, the desktop mirrors the laptop's list). Hermes cannot pin output caps
(per-model `max_tokens` is not read by the installed build; only `context_length` is), so the
inext profile pins context only.

**Fallbacks cannot absorb a context overflow.** The same log shows LiteLLM failing over to
`gemma-4-26b` (since retired), which was also 64K, and failing identically. Every local model shares one
window by design, so a fallback list is the wrong tool for this failure.

**`context_window_fallbacks` — considered and rejected.** LiteLLM's own error suggests it,
and it looks ideal: overflow on the small window, auto-retry on a bigger one. It is
pathological here. Only one dGPU model is resident, so each escalation is a ~15-30s swap,
and the *next* turn routes back and swaps again — thrashing every message of a long session.
Worse, the small-window attempt must **load** the model before it can reject the request, so
each rejection costs a full ~18s load.

## LiteLLM

- **`main-latest` drifts, and a stale one breaks the upstream hop (2026-10-18).** With the
  image pulled three months earlier, every gateway request to `qwen3.8-flash-next` failed
  after ~34s with `litellm.InternalServerError … OpenAIException - Connection error`
  (underlying `httpx.ConnectError`), while the same `strata:8080` answered `200` to both
  `urllib` and `httpx` *from inside the LiteLLM container*. `podman pull
  ghcr.io/berriai/litellm:main-latest` (a 25-hour-old build) plus
  `podman-compose … up -d --force-recreate litellm_server` fixed it — same config, same
  network. **When the gateway alone fails and the upstream is provably reachable, refresh
  the image before debugging the network.**
- **Takes ~30-60s to become ready** after `up`/`restart`. Requests before then return an
  empty body that looks like a model failure. Poll `/health/liveliness`.
- **`request_timeout: 600`** — local inference trips the default; a cold load plus vision
  prefill surfaced as a useless `InternalServerError - Connection error`. Don't lower it.
- **Fallbacks match the name as *requested*, not resolved.** `server-qwen3.8-27b` does not
  inherit a fallback declared for `qwen3.6-35b` — it fails with `No fallback model group
  found for original model_group=server-qwen3.8-27b`. Every model group needs its own entry.
- **Do not list one machine's models in the other's config.** The laptop once carried the
  desktop's entries pointing at an unreachable host; once the laptop gained its own
  `gemma-4-26b` (since retired) that became a duplicate `model_name` and LiteLLM would have load-balanced
  across a live and a dead endpoint.
- **The server-side LiteLLM is in-repo and live — edit it here (2026-10-17).**
  `compose.yml` runs it as `litellm_server` (profiles `server_home` / `server_work`, published :4000 →
  chat.gusev.tech) mounting **`litellm-config.desktop.yaml`**, which now fronts `strata`
  and exposes exactly one local model, `qwen3.8-flash-next`. The old
  `litellm-config.server.yaml` (and its `qwen3.8-27b`/`qwen3.6-35b` entries plus the
  non-dotted `model_group_alias` pair) was **deleted 2026-10-17**. `litellm-config.desktop.yaml`
  is the live desktop config now — the old note calling it legacy is superseded.
  **Editing it needs a container restart, not just a file write (2026-10-19).** LiteLLM
  caches the parsed config in memory and in its postgres, so after changing a window or an
  entry it keeps advertising the old values even though the file inside the container is
  already current. `podman restart litellm_server`, then verify on `/v1/models` — that is
  how the 262144 window was confirmed live.
  **Recreating `strata` needs the same restart (2026-10-19).** A recreated container comes
  back on a **new bridge IP** (10.89.0.6 → 10.89.0.12 was observed), and `litellm_server`
  keeps failing with `OpenAIException - Connection error` against the old address even
  though `httpx`/`urllib` from inside its own container reach the new one fine. So the rule
  is: **`podman-compose up -d` (which recreates strata) is always followed by
  `podman restart litellm_server`** — the same class of stale-state trap as the config
  cache above. `smoke.py` catches it as vision + approval failures while direct :8080 works.
- **`reasoning_effort` needs `allowed_openai_params` — `drop_params: true` eats it
  otherwise (2026-08-24).** For an unrecognised `openai/*` model LiteLLM raises
  `UnsupportedParamsError`, and `drop_params: true` converts that into a **silent** drop:
  no warning, no log line, just a full-reasoning response. Adding
  `allowed_openai_params: ["reasoning_effort"]` to a model's `litellm_params` forwards it
  verbatim — LiteLLM does no normalization on the value, so `xhigh` survives (unlike
  Bifrost). **Both hops must allowlist it**: a laptop request to `server-qwen3.8-27b`
  crosses the laptop's LiteLLM *and* the desktop's, and either one dropping it loses the
  param. This was deliberately **not** applied to the retired `gemma-4-e2b` and
  `lfm2.5-24b` — E2B ran `--reasoning off` as a correctness requirement and LFM2.5's template
  defines no effort vocabulary, so the drop there was load-bearing, not a bug. Both are gone
  as of 2026-10-18; every local chat model now allowlists the field.

### OpenCode Go entries — cloud fallbacks (2026-10-22)

Both gateways carry the **OpenCode Go** entries (`glm-5.3-flash`,
`deepseek-v4.1-flash`, `beam-free`) pointing at
`https://opencode.ai/inference/go/v1` with `api_key: os.environ/OPENCODE_GO_API_KEY`
(added to `ai/litellm.env`). Facts established at rollout:

- **Only OpenAI chat/completions models are wired.** OpenCode's own endpoint table puts
  `qwen3.8-*`, `qwen3.7-plus`, `claude-haiku-5-5`, `minimax-m3` on an Anthropic-format
  endpoint and `grok-4.7`, `gpt-6-luna`, `gpt-5.6-luna`, `muse-spark-*` on a Responses
  endpoint; none of those work through litellm's `openai/` provider. `glm-5.3-flash` is the
  vendor's own example model, and the three wired models are all on the chat/completions path.
- **Headers per OpenCode's client rules** (`extra_headers` per deployment, accepted by
  litellm for every provider): `User-Agent: litellm-gateway/1.0` (they require a real agent
  identity, not a generic SDK UA); `x-opencode-session: litellm-gateway-0001` — **one fixed
  session id for all gateway traffic**, which degrades their routing/prompt-cache
  optimization; accepted, because per-conversation ids through a proxy need a hook and the
  gateway is not that code. Non-secret, so it lives in the yaml.
- **Caps follow the vendor catalog** (raised 2026-11-16; the desktop mirrors the full
  windows since 2026-11-24): every Go entry advertises its published window, and the Hermes
  pin mirrors it. A client overrunning the cap gets a clean gateway rejection, not a silent
  1M-token bill.
- **`reasoning_effort` flows through to the Go endpoint even without an allowlist** —
  `drop_params` does not eat it for openai-compatible providers, and the upstreams validate
  it. Measured 2026-10-22 through the gateway: `glm-5.3-flash` **400 on `none`**
  ("GLM-5.3 is thinking-only"), ✓ `medium`, ✓ `xhigh`; `deepseek-v4.1-flash` ✓ on all
  three; `mimo-v2.6-flash` **400 on `xhigh`**, ✓ `none`, ✓ `medium` (removed 2026-11-24).
  `beam-free` ✓ on all four levels (measured 2026-11-24 through the gateway: `none` answers
  directly with non-empty `content`; the one trap is `max_tokens=16`-sized budgets — reasoning
  eats them and `content` comes back empty, so aux roles need room to think). The live Hermes
  mapping in the inext profile: `compression`→beam-free sends `none`, `web_extract`→beam-free
  sends `medium`; `approval`→qwen
  sends `none` (verified 200 through the gateway 2026-10-26); `title_generation` is local;
  a `qwen3.8-flash-next` `xhigh` request falling back lands on glm/deepseek, both of which
  accept `xhigh`. **Do not point any `reasoning_effort: none`
  role at `glm-5.3-flash`**.
- **`beam-free` replaces `mimo-v2.6-flash` (2026-11-24).** Free, text-only, 1048576/131072,
  outside the Go allowance; TokenDyno Go 159 t/s, TTFT 0.66s (mimo: 90 t/s, 1.7s); its 30-day
  retention and geographic blocklist are irrelevant from Canada. The `glm-5.3` flagship
  (added 2026-11-18; measured then: `none` 200, `medium` ✓, `xhigh` ✓ — not thinking-only)
  was removed from both LiteLLM configs 2026-11-24; it was never in a fallback chain.
- **Fallback chains** (`router_settings.fallbacks`): both gateways carry
  `qwen3.8-flash-next → [glm-5.3-flash, deepseek-v4.1-flash]` and
  `gemma-4-e2b → [beam-free]` (the `tiel-coder-35b → [deepseek-v4.1-flash]` chain went
  with the model on 2026-10-26; the desktop mirrors the laptop's full model list since
  2026-11-24, so the gemma chain exists on both). Fallback fires on **errors and timeouts
  only** — a queued-but-alive llama-server never triggers it, which is the whole point:
  local first, Go only when local is stalled.
- **Spend tracking is unverified for these ids.** `log_model_api_calls_to_db` records
  requests, but litellm's cost map knows zhipu/deepseek ids, not `openai/<go-id>` aliases,
  so the UI's spend for Go traffic is likely $0. The **OpenCode console is the authoritative
  quota meter** (5-hour/weekly/monthly dollar limits per model); watch it, not the gateway.
- **Restart rule unchanged for yaml edits, and an env-file change needs a full recreate
  (measured 2026-10-22):** `podman-compose up -d litellm` does **not** recreate when only
  `litellm.env` content changed — the container keeps its old env and the new
  `os.environ/OPENCODE_GO_API_KEY` resolves to nothing, so the Go entries silently vanish
  from `/v1/models`. The fix is `podman rm -f litellm` then `up -d litellm`. The same applies
  to `litellm_server` on the desktop. After recreate, verify on `/v1/models` that the three
  Go names appear.

### Remote outage handling — how the gateway fails over to local (2026-10-22, revived)

**Supersedes the 2026-10-16 "busy = wait" state for `qwen3.8-flash-next` on the laptop.**
The fail-fast machinery below is back, now landing on Go cloud instead of local: the
`api.gusev.tech` entry carries `timeout: 180` / `stream_timeout: 180`,
`model_info.cooldown_time: 300` and `allowed_fails_policy:
TimeoutErrorAllowedFails: 0`, and `model_group_retry_policy` gives
`qwen3.8-flash-next: TimeoutErrorRetries: 0`. A dead desktop costs one 180s probe, then
5 minutes of instant failover to `glm-5.3-flash`. The 180s ceiling is the 2026-08-25
measurement: desktop prefill leaves ~130-160s of headroom for a warm 262K turn, and the
known false-positive is a **cold desktop restart** (~6.5 min first boot), which spills one
request to Go and then cools. **Accepted.**

The 2026-10-16 "fallbacks = thrash" rationale still holds for *local* fallbacks (every
escalation is a full GPU reload) and for `context_window_fallbacks`; a cloud fallback has no
reload cost, so the rule applies only to GPU groups. Everything below is the 2026-08-25
design, which this change restores.

The laptop routes `qwen3.8-flash-next` through the desktop's LiteLLM at
`https://api.gusev.tech/v1`. (The text below predates the 2026-10-17 rename
`server-qwen3.8-27b` → `qwen3.8-flash-next`; the mechanism is identical.) When the desktop is off (TCP blackhole — the dominant
failure shape for a powered-off machine with a DynDNS IP), the old behavior was to hang
for ~30 minutes before falling back to local `qwen3.6-35b`. Root cause: `request_timeout:
600` × (`num_retries: 3` + initial attempt) = up to 40 min per request, and LiteLLM's
cooldown mechanism was entirely disabled for this topology.

**Why cooldown was disabled.** In LiteLLM 1.99.0 (the running build), `_is_cooldown_required`
in `router_utils/cooldown_handlers.py` returns `False` for any exception whose string
contains `"APIConnectionError"` — the common shape for connection-refused/DNS failures.
For the dominant blackhole shape (`httpx.ConnectTimeout` → openai `APITimeoutError` →
litellm `Timeout`, status 408), cooldown *is* possible, but the per-group `allowed_fails`
setting only works for multi-deployment groups. Single-deployment groups (like each remote
entry) are exempted by a safety net: a plain int `allowed_fails` is ignored, and only an
explicit per-exception-type `model_info.allowed_fails_policy` overrides it.

**The fix, verified against the running build:**

- Per-deployment `litellm_params.timeout` and `litellm_params.stream_timeout` override the
  global `request_timeout: 600`. Both keys are required because agents use the streaming
  path (`_get_stream_timeout` reads only `stream_timeout`, never `timeout`).
- Per-deployment `model_info.cooldown_time` and `model_info.allowed_fails_policy` with
  `TimeoutErrorAllowedFails: 0` cause the first timeout failure to immediately cool the
  deployment for 300 seconds. During cooldown, deployment selection raises
  `RouterRateLimitError`, which `async_function_with_fallbacks` catches — instant fallback
  to `qwen3.6-35b`, zero extra wait.
- `model_group_retry_policy` with `TimeoutErrorRetries: 0` prevents any retry on timeout
  errors for the remote groups, so the first request in an outage costs exactly one 180s
  attempt before falling back.

**`timeout: 180` covers any legitimate warm desktop turn.** Desktop prefill is 743 t/s;
at 180s that is ~133K tokens — exceeds the 131K window. Entries are `ttl: 0` (resident),
so cold loads are only from cross-model switches (~18s overhead). 180s is the ceiling
that eliminates false-positives while cutting outage detection from ~30 min to ~3 min.

**`cooldown_time: 300` means one wasted 180s probe per ~5 min during a sustained outage.**
After 300 seconds the router re-tests the remote; if still dead, another 180s attempt and
a fresh cooldown cycle begins.

**Resulting behavior:**

| scenario | before | after |
|---|---|---|
| remote healthy | baseline | unchanged (180s ≫ normal TTFB) |
| first request in outage | ~30 min dead time | ~180s → immediate fallback to `qwen3.6-35b` |
| subsequent requests within 300s | full 30-min chain **again** | **instant** fallback, zero wait |
| recovery | — | after 300s one probe re-tests remote; still down ⇒ another ~180s + fresh cooldown |

**Known residual: connection-refused/DNS shape.** If the host fails fast (SYN refused or
NXDOMAIN), LiteLLM raises `APIConnectionError`, which this build refuses to cool down and
has no `model_group_retry_policy` field for. Each request then costs up to 4 × 180s ≈ 12
min with no learning. The realistic "desktop is off" shape is the blackhole-timeout case
above; fixing this would require weakening local-model retry behavior, which isn't worth
it.

**Background health checks (`health_check_interval` + `enable_health_check_routing`) were
evaluated and rejected.** In a single-deployment group the "all candidates unhealthy →
bypass filter" safety net sends traffic back to the dead endpoint anyway. Probes also cost
real completions that would evict/pin resident local models.

**Global `request_timeout: 600` and `num_retries: 3` are untouched.** They are needed for
local llama-swap cold loads, vision prefill, and swap-in time. The remote-group changes
only affect the two remote entries.

## Operational gotchas

- **502 `proxy error: EOF` right after a stream = llama-swap reusing a connection
  llama-server already closed.** llama-swap pools idle upstream keep-alive sockets;
  llama-server advertises keep-alive on streamed responses and then closes them anyway,
  so the next request lands on the dead socket and 502s. Reads like "model is busy"
  because it fires during back-to-back streaming jobs (a 118-chunk run failing at
  chunk 52). Fix landed 2026-10-16: `disableKeepAlives: true` on **every** model in every
  `llama-swap*` config — one fresh TCP connect per request, <1 ms on localhost.
  Per-model key only; there is no global switch (verified against llama-swap
  `config-schema.json`).

- **Episodic `400 Invalid model name passed in model=<name>\x00\x00...` (2026-08-24).**
  The desktop's LiteLLM intermittently rejects a model name that arrives NUL-padded.
  Confirmed to be LiteLLM's own error (`proxy/route_llm_request.py:152`,
  `ProxyModelNotFoundError`) — the string exists in neither llama-swap nor llama-server,
  so the padded name really does reach LiteLLM's router.

  **It comes in bursts, not at a steady rate.** Measured the same request repeatedly
  against `chat.gusev.tech`: one window gave 3/8 failures, a later window gave **0/40**.
  Do not conclude it is fixed from a clean run, and do not conclude a rate from a small
  sample — an early 8-request burst looked like an HTTP/1.1 correlation that a 20-per-
  protocol rerun completely erased.

  Ruled out: the laptop hop (reproduces calling the desktop directly); `model_group_alias`
  (the direct name `qwen3.8-27b` fails at the same rate as the alias `server-qwen3.8-27b`);
  config drift (`/v1/models` returns all four names clean and correctly sized); and
  HTTP/2 vs HTTP/1.1. A separate, possibly unrelated failure mode appears as client
  **timeouts** on the same endpoint, including on `server-qwen3.6-35b` — plausibly the
  24GB card cold-loading the other model, which is expected cost, not a fault.

  **Retrying the identical request has always succeeded.** `num_retries: 3` does not cover
  it because a 400 is not a retryable status; `litellm_settings.retry_policy.
  BadRequestErrorRetries: 2` would (the field exists in this build). That is a mitigation
  with a real cost — genuinely malformed requests get retried too — so it is a deliberate
  choice, not an obvious win.

  **Not yet root-caused.** The deciding evidence is on the desktop and was never captured:
  `podman logs litellm_server` around a failure. If the name arrives padded it is Caddy's
  `reverse_proxy`; if it arrives clean the corruption is inside LiteLLM.

- **Editing a bind-mounted file replaces its inode**, so the container keeps serving the
  old one. `podman-compose up -d` is a no-op (nothing in the compose file changed) and
  llama-swap's own 2s config poll watches the stale inode. **`podman restart
  llama_swap_nvidia` is the fix** after any config edit.
- **`localhost` resolves to `::1` first.** llama-server binds IPv4 `0.0.0.0`, so podman's
  IPv6 forward accepts then resets — `Connection reset by peer`, which reads as a dead
  process. Use `127.0.0.1`. This also makes containers report `(unhealthy)` spuriously.
- **Thinking models return empty `content` on small budgets.** A 9B asked to "reply with
  just OK" spent 176 tokens reasoning first, and returned empty at `max_tokens: 16`.
  Give local models 400+, and 1200+ if the test must see an answer.
- **opencode hides reasoning unless the custom model declares it (2026-10-20).** Poly
  streams thinking as OpenAI-style `delta.reasoning_content`, and opencode 2.0.29's bundled
  `@ai-sdk/openai-compatible` maps that field to reasoning parts — but a custom model with
  no models.dev entry defaults to non-reasoning, so the TUI stays in its pre-content
  "prefill"/working state for the whole thinking phase and then drops the trace.
  `"reasoning": true` in `provider.custom.models.<id>` (restart opencode) makes it render.
  LiteLLM passes the field through unchanged; it is not the blocker.
- **Only one dGPU model is resident.** `groups: swap: false` keeps multiple resident on the
  iGPU but the 8GB card cannot co-locate the large models — switching is an inherent
  ~15-30s swap.
- **Deliberately not used:** `--mlock` (fights llama-swap's TTL load/unload).
- **`healthCheckTimeout: 60` is too low — recommended, not yet landed (2026-08-09).** With
  `--load-mode none` the 22.66 GB GGUF is read from disk with **no mmap on every load**, and
  60s is not a safe budget for that on this laptop. If llama-swap kills a load mid-flight it
  looks like a mystery failure under agentic churn. **300** is the safe value — already set
  in `llama-swap-nvidia.yaml` and `llama-swap-intel.yaml`; the old
  `llama-swap-server.yml` recommendation died with the file on 2026-10-17. Raise it before
  running any benchmark sweep — it is a confound in every cold-load measurement.

### Strata (desktop) gotchas

- **`ulimits.memlock: -1` is mandatory.** The engine page-locks the expert arena; without
  it the container fails at startup. Verify: `podman inspect strata --format
  '{{.HostConfig.Ulimits}}'`.
- **`stop_grace_period: 90s`, not the repo default 5s.** Releasing a page-locked arena on
  SIGTERM regularly exceeds 10s (upstream documents `docker stop -t 60`), and a SIGKILL
  mid-release leaves the arena to the OOM reaper.
- **First start is minutes of silence, not a hang.** The setup pass unpacks the pack,
  fetches the MTP draft and loads the arena before :8080 opens; the image's healthcheck
  carries `--start-period=600s` for that reason. Watch `podman logs -f strata`.
- **`STRATA_ARENA_PIN_GIB=40` of 96GB is the desktop's whole memory contract.** The arena
  is page-locked *and* the desktop is a daily driver — raising the pin trades desktop
  responsiveness for expert-cache hits, and there is no zram-style safety net for pinned
  pages.
- **The models dir is mounted writable on purpose.** Strata writes `<shard>.done` checksum
  markers next to the GGUFs; `:ro` breaks first-boot verification. Every llama-swap mount
  in this repo is `:ro`/`:z,ro` — do not "fix" this one to match.
- **Both Strata mounts need the SELinux `:z` label** (`/models:z`, `/data:z`). Without it the
  container cannot write the pack, the MTP draft or the checksum markers on an Enforcing
  host — the failure surfaces mid-setup, not at start. The data dir is
  `${STRATA_DATA_DIR:-/var/mnt/data/llama/strata}`; on Fedora Atomic keep it under
  `/var/mnt/data` (the canonical path `/mnt/data` aliases to).
- **podman is undocumented upstream.** Strata's docs assume Docker + nvidia-container-toolkit
  and never mention podman. `base_nvidia`'s `deploy.resources.reservations` is what this
  repo uses for `nvidia_llama_swap`, so it is the first thing to trust — and the first
  thing to replace with `nvidia-ctk cdi generate` + `--device nvidia.com/gpu=all` if the
  container starts without a GPU.
- **The CUDA image is CUDA-only, and the HIP image is HIP-only.** There is no ROCm in the
  `server_home` image and no CUDA in `strata_hip`, and a mixed HIP+CUDA run is unsupported
  upstream — the 7900 XTX never runs the LLM beside the 5070 Ti in one engine. `server_work`
  runs the whole model on the 7900 XTX (HIP) and leaves the 5070 Ti free — STT is CPU-only
  (`whisper_cpp`); see
  [`server_work`](#server_work--strata-on-the-7900-xtx-through-hip-2026-10-26).
- **`STRATA_ALLOWED_HOSTS=strata` is required for the gateway hop.** Strata's DNS-rebinding
  protection answers only to the names it knows (loopback, the host, LAN addresses) and
  rejects anything else with `403 Host 'strata:8080' is not allowed`. LiteLLM reaches it by
  the compose service name, so the name must be allow-listed: `allowed_hosts` in the
  generated `strata-<model>.json`, or `$STRATA_ALLOWED_HOSTS` (comma-separated; the port is
  dropped, so `strata` is right). Setting an API key also turns the check off — the env var
  is the smaller change and keeps :8080 keyless.
- **`grep VmLck` does NOT verify the arena on this engine version.** The arena is pinned with
  `cudaHostRegister(... | cudaHostRegisterMapped)` (`src/core/pinned.cu`), not `mlock`, so
  `/proc/<pid>/status` reports `VmLck: 0` and `smaps_rollup` `Locked: 0` while the whole
  arena is registered. Read `/metrics` instead — `arena_mib` is the arena, and the expert
  cache is `expert_cache_mib`/`expert_slots` — and sanity-check that the engine process has
  the arena as *anonymous* RSS (`RssAnon`) with `Swap: 0`.

## Benchmarking

**Every number in this file was produced by
[amidg/llm-benchmarking](https://github.com/amidg/llm-benchmarking)** — stdlib-only scripts
(`smoke.py`, `llmbench.py`, `parallel.py`, `coding.py`), no dependencies, no venv. It used
to live at `ai/bench/` and was split out so it can be pointed at any OpenAI-compatible
stack.

Local checkout on this machine: `~/Projects/llm-benchmarking`.

### Setup

```bash
git clone git@github.com:amidg/llm-benchmarking.git ~/Projects/llm-benchmarking
cd ~/Projects/llm-benchmarking
export LITELLM_ENV=~/Projects/dockerfiles/ai/litellm.env   # or LITELLM_MASTER_KEY directly
```

On the **laptop** `LITELLM_ENV` is the only wiring needed — the scripts default to
`localhost:8081` (primary GPU), `:8082` (secondary) and `:4000` (gateway), which matches.
Without a key, `smoke.py --endpoint-only` still works.

On the **desktop**, **Strata** is on host port **8080** (there is no llama-swap there), so
`smoke.py`'s tier probe reports the primary GPU unreachable. Either edit `TIERS` at the top
of `smoke.py`, or use `llmbench.py --endpoint http://localhost:8080/v1`. The gateway checks
are unaffected — LiteLLM is on 4000 on both machines, and going through the gateway is the
better test anyway.

The same applies to **strata-poly on the laptop**: drive it with
`llmbench.py --endpoint http://localhost:8080/v1 --models tiel-coder-35b-a3b-ud-q3_k_xl`,
and free the card with `POST :8080/api/models/unload` **with a JSON body**
(`-H 'Content-Type: application/json' -d '{}'` — a bare POST answers `send application/json`);
the poly server has its own unload endpoint, and llama-swap's `:8081` endpoint cannot free it. `smoke.py`'s laptop tier
probe will not see `:8080` — it probes `:8081`/`:8082`.

**Strata numbers now exist — see the desktop section below.** Every other performance
figure in this file is llama.cpp, on the laptop. The desktop's Strata tier was first
measured 2026-10-18 (the `ai/reports/strata-report-2026-10-18.md` snapshot was removed
2026-12-04; git history retains it); the numbers and their
caveats live in [Measured performance — desktop Strata](#measured-performance--desktop-strata-2026-10-18).

### When to run what

```bash
./smoke.py                    # after ANY config edit, container restart, or model swap
./smoke.py --quick            # just show what is loaded where (no generation)

./llmbench.py --models gemma-4-26b-a4b gemma-4-e4b --tests perf --rounds 3
./llmbench.py --models gemma-4-26b-a4b gemma-4-e4b --tests all   # before promoting a config
./llmbench.py --models qwen3.8-flash-next --fail-on-regression  # CI gate

./coding.py --models tiel-coder-35b-a3b-ud-q3_k_xl \
  --endpoint http://127.0.0.1:8080/v1 --json coding.json         # coding arm, strata-poly
./coding.py --models a b --only lru_cache parse_duration         # subset
```

`smoke.py` is the gate after any change to this repo. It replays the exact `max_tokens=16`
approval shape and flags empty-content responses — that is how the smart-approval breakage
was found, and it is the one failure mode a "does it respond" check misses.

`llmbench.py --tests all` is what a config must pass **before being promoted** into the main
tier: `tools` 4/4, `quality` no worse than the incumbent, and `vision` passing on a real
image. On the desktop, the equivalent gate runs against `qwen3.8-flash-next` — and note
`smoke.py`/`llmbench.py` speak OpenAI, so they need `--endpoint http://localhost:8080/v1`
(the desktop's Strata has no unload endpoint; it is resident by design). The laptop's
strata-poly is resident too, but it **does** answer `POST :8080/api/models/unload` — with a
JSON body (`-H 'Content-Type: application/json' -d '{}'`; a bare POST is rejected) — which is
how the card is handed back to llama-swap for the incumbent arm of the A/B.

### Reading its output against this stack

`llmbench.py --tests perf` prints `prefill`, `decode` and `deep`. **`deep` is the number
this stack is tuned on** — see [Decode is two numbers](#decode-is-two-numbers-and-mixing-them-wastes-days).
The `--n-cpu-moe`, thread and quant tables above are all `deep` figures at
`--perf-lines 320` (~6.5-8.6K prompt).

**`--perf-lines 2800` does not give ~58K — it gives 78,275 tokens and overflows a 65536
window**, failing every round with `request exceeds the available context size`. The real
rate is **~27.95 tokens/line**, so **use `--perf-lines 2100`** for ~58K.

Two harness bugs were found and fixed on 2026-08-06 (fixes are local in
`~/Projects/llm-benchmarking`, **not yet pushed upstream**):

- **`longctx` had never run.** Its `TESTS` lambda omitted `a.timeout` while every sibling
  passed it, so it raised `TypeError` on every invocation. That is why no longctx figure
  appears anywhere above.
- **`t_longctx` budgeted `max_tokens=64`**, violating the repo's own rule 4. On a thinking
  model the budget goes to reasoning and `content` comes back empty, so it reported
  `found: false` — a **false capability failure**. At 1200 both models retrieve the needle
  at 60% depth in 49,968 tokens. Now budgets 1200 and reports `empty` separately.

Its own `AGENTS.md` documents the interpretation traps in detail. The three that have
actually bitten this stack:

- **Give tests a thinking-model-sized budget.** `t_tools` and `t_quality` once ran at
  400/300 tokens; a model that spent the whole budget reasoning scored identically to one
  that answered wrong. A **3/4 where a different case fails each run is a budget problem,
  not a defect.** Both now budget 1200 and report `empty` separately.
- **Repeated identical prompts hit the prompt cache.** A single-model loop shows `ptok=4`
  on rounds 2+ and a meaningless prefill number. `llmbench.py` avoids this by alternating
  models, which flushes the cache — only round 1 is valid otherwise.
- **Vision must be tested with a real image** — see the vision floor above. Every
  configuration that crashed on an image passed a full 6524-token text prefill first.

### Practical notes for this hardware

- **Free the GPU first.** `curl -s -X POST 127.0.0.1:8081/api/models/unload`. A model left
  resident from a previous run skews the first measurement and can OOM a second load.
- **Keep a run's summed GGUF footprint ≤ ~40 GB** on this laptop (62 GB RAM, zram 8/8 full).
  Three ~20 GB models (59 GB) read 15-27 t/s deep; **two 22.7 GB 35Bs (45 GB) already
  depressed** tiel/qwen to 28/27 t/s; the same tiel read **40.5** against 13.6 GB LFM2.5
  (36 GB total). Every large-fileset run re-reads 13-23 GB per swap and kernel reclaim
  throttles the decode that follows. Check `cut -d' ' -f1 /proc/loadavg` and `free -h`
  first, and remember `whisper_cpp` transcribes on the CPU with `-t 8` — a concurrent
  transcription eats eight threads of benchmark headroom (the old `whisper_server_igpu`
  runaway at 300%+ CPU is history).
- **Long runs belong in the background.** `--tests all` across two 35B models takes 20-40
  minutes; model swaps (~15-30s each) dominate. Poll the output file rather than blocking.
- **Watch `free -h`, not just `nvidia-smi`.** `--n-cpu-moe` puts ~20 GB in system RAM, and
  the Arc allocates against `MemFree`. Memory pressure has killed the whole stack mid-run.
- If you tune anything, **update the tables in this file in the same commit**, with the
  measurement that produced the change.

```bash
curl -s 127.0.0.1:8081/v1/models | jq '[.data[]|{id,status:.status.value}]'
podman logs --tail 20 llama_swap_nvidia
nvidia-smi --query-gpu=memory.used,memory.total --format=csv
free -h                                          # iGPU "VRAM" is host RAM
curl -s -X POST 127.0.0.1:8081/api/models/unload  # free the GPU between runs
```

### `server_work` conversation cache — candidate, not yet measured (2026-12-03)

- Engine options belong in `STRATA_SET` on `strata_hip`, not in `user_args`: `strata launch --set KEY=VALUE` becomes an engine flag (`conversation-spill-persist=on` becomes the bare `--conversation-spill-persist`), so Strata keeps generating `args` in the run config. Current candidate: `conversation-cache-mib=12288 conversation-spill-persist=on conversation-spill-mib=32768 conversation-cache-slots=2 conversation-cache-min-tokens=10000`. This intends one parked 500K snapshot in RAM (budget ~12 GiB) and older parked snapshots on the persistent SSD tier under `<data>/conversation-spill`; the active conversation's KV is untouched.
- `env_to_user` is a **server** key with no `--set`/env equivalent (server.py reads `cfg["env_to_user"]`). `ai/strata-hip/strata-swift-iq3_s.json` is therefore the tracked copy of the live config with only that key added; copy it by hand over `/var/mnt/data/llama/strata-hip/install/strata-swift-iq3_s.json`. Everything else in that file stays setup-generated and host-owned.
- 12288 MiB is an estimate, not a measurement: a 500K snapshot at k8v4 is roughly 6-9.3 GiB. Read `parked ... snapshot_bytes=N` from the engine log and set the budget to N + ~2 GiB before promoting. Verify with `/metrics` → `conversation_cache` and `usage.prompt_tokens_details.cached_tokens` on a second visit.

