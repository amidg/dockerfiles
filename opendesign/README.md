# OpenDesign

Self-hosted AI design workspace (daemon + Studio UI), moved here from `~/Projects/homelab/opendesign` on 2026-12-30. Local-only on this laptop; no external hostname, no firewalld allowance for 7456/tcp, no host network.

## Files

- `Containerfile` — builds `localhost/opendesign:latest` from `ghcr.io/nexu-io/od:latest`, adds official musl `opencode` v2.7.0 (sha256-pinned), and removes the `--dir` flag from `byok-opencode.js` (OpenCode 2.x dropped it; daemon already spawns with cwd set).
- `compose.yml` — rootless podman service: `localhost/opendesign:latest` (`build: .`), `7456:7456`, external `ai_llama-swap-network`, `${OPENDESIGN_DATA_ROOT:-/var/mnt/data/opendesign}:/app/.od:Z`, plus read-only `${HOME}/.config/opencode:/tmp/xdg-config/opencode:ro,z` (XDG_CONFIG_HOME=/tmp/xdg-config). `user: "1001:1001"` runs the image's `open-design` user; `userns_mode: keep-id:uid=1001,gid=1001` maps host `dmitrii` (1000:1000) to container 1001:1001 so the bind-mounted data dir stays writable under rootless podman. `OD_BIND_HOST: "::0"` (dual-stack wildcard) avoids OpenDesign's hardcoded `127.0.0.1` <-> `localhost` powered-preview split, so `http://localhost:7456` is a valid primary origin.
- `.env` — gitignored (`*.env` in repo root), contains `OD_API_TOKEN`, `chmod 600`. Same token as `~/.hermes/.env`. Auth is disabled inside the daemon (`OD_DISABLE_API_AUTH: "1"`) so Hermes' stdio MCP client (which sends no Authorization header and arrives via podman port-forward) can reach the API; loopback-only exposure is enforced by not opening 7456/tcp in firewalld.

## Run

```sh
cd /var/home/dmitrii/Projects/dockerfiles/opendesign
podman-compose up -d
podman logs --tail 20 opendesign
```

The image is built locally from the Containerfile (`podman-compose build`), then `podman-compose up -d`.

UI: `http://localhost:7456` (or `http://127.0.0.1:7456`). `/onboarding` is already completed and shows the Cloud sign-up screen; go straight to `/`.

## Model provider: LiteLLM / deepseek-v4.1-flash

LiteLLM must be up on `ai_llama-swap-network` (`litellm_laptop:4000`):

```sh
cd /var/home/dmitrii/Projects/dockerfiles/ai
podman-compose -f compose.yml --profile laptop up -d postgres litellm_laptop
```

- `OD_ALLOWED_INTERNAL_HOSTS=litellm_laptop` permits the daemon to reach the gateway.
- `<data root>/app-config.json` has `agentId: "byok-opencode"` and `agentModels["byok-opencode"].model = "deepseek-v4.1-flash"`.
- In the OpenDesign UI (Settings -> Bring Your Own Key, stored in browser localStorage, one paste per browser): provider OpenAI, API key `LITELLM_MASTER_KEY` from `../ai/litellm.env`, base URL `http://litellm_laptop:4000/v1`, model `deepseek-v4.1-flash` (Fetch models -> Test -> Continue); leave `reasoning_effort` unset. LiteLLM injects `x-opencode-session`, required by Opencode Go.
- No image/media provider configured.

Verified BYOK chat via `/api/runs` and `/api/chat`: opencode v2.7.0 runs `--format json` with stdin prompt, LiteLLM `deepseek-v4.1-flash` responds, run status `succeeded` with streamed `text_delta`.

## Hermes MCP (default profile)

`~/.hermes/.env` holds `OD_API_TOKEN` and `OD_DAEMON_URL=http://127.0.0.1:7456`; `~/.hermes/config.yaml` has the `open-design` stdio MCP entry (`podman run --rm -i --network host ... node /app/apps/daemon/dist/cli.js mcp`). Restart Hermes after changing `.env` — a stale exported shell variable wins over the file.

## Verification

```sh
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:7456/api/health   # 200
curl -s http://127.0.0.1:7456/api/app-config | jq '.config.agentModels'
podman-compose ps
```

From Hermes: `mcp__open_design__list_projects` / `list_skills` / `list_plugins` return data.
