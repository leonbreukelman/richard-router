# richard-router

`richard-router` is a small OpenAI-compatible model router for Hermes Agent.
Hermes sees one custom provider and one virtual model (`coding`). The router
maps that virtual model to fixed upstream model endpoints and fails over when
the primary provider is unavailable.

Default example:

```text
Hermes -> richard-router model "coding"
       -> NVIDIA z-ai/glm-5.2 primary
       -> OpenRouter z-ai/glm-5.2 fallback
```

Hermes does not need to know about NVIDIA, OpenRouter, or real model IDs.

## What it exposes

```text
GET  /health
GET  /v1/models
POST /v1/chat/completions
GET  /v1/pool
```

`GET /v1/models` returns only your configured virtual models, for example:

```json
{"object":"list","data":[{"id":"coding","object":"model","owned_by":"richard-router"}]}
```

## Quick start

```bash
git clone https://github.com/leonbreukelman/richard-router.git
cd richard-router
cp .env.example .env
cp config/router.example.yaml config/router.yaml
# edit .env and add NVIDIA_API_KEY + OPENROUTER_API_KEY
uv sync
uv run dotenv -f .env run -- uvicorn richard_router.main:app --host 127.0.0.1 --port 4000
```

Smoke check:

```bash
curl http://127.0.0.1:4000/v1/models
```

## Inbound authentication

`config/router.yaml` enables optional bearer auth through one env var:

```yaml
auth:
  api_key_env: RICHARD_ROUTER_API_KEY
```

Put a random key in `.env`:

```bash
RICHARD_ROUTER_API_KEY=<your key>
```

When that variable is set and non-empty, `GET /v1/models`, `GET /v1/pool`, and
`POST /v1/chat/completions` require it — sent either as
`Authorization: Bearer <key>` or `x-api-key: <key>`. A missing or wrong key
returns `401 unauthorized`. `GET /health` is always open so probes keep working.
When the variable is empty or unset, auth is off, which is fine for
loopback-only development and not for anything reachable from a network.

It is one shared inbound secret: turning it on affects loopback clients too, so
set the key in each local Hermes profile as well. The variable reaches the
server from the environment it starts with (`.env` via `dotenv`, systemd
`EnvironmentFile`, Docker `env_file`); after editing `.env`, restart the router.

```bash
curl -H "Authorization: Bearer $RICHARD_ROUTER_API_KEY" http://127.0.0.1:4000/v1/models
```

### Status CLI with auth

`richard-router status` sends the key from an environment variable whose name
defaults to `RICHARD_ROUTER_API_KEY` (override with `--api-key-env NAME`). The
CLI does not read `.env` itself, so load it first:

```bash
uv run dotenv -f .env run -- richard-router status
```

Without that wrapper the variable is missing and the command prints
`HTTP 401: Unauthorized`. The same applies when polling, e.g.
`uv run dotenv -f .env run -- watch -n 1 uv run richard-router status`.

## Exposing on a LAN

The commands above bind `127.0.0.1:4000`, so only local processes can connect.
To serve other machines on your network, bind all interfaces or the host's LAN
address:

```bash
uv run dotenv -f .env run -- uvicorn richard_router.main:app --host 0.0.0.0 --port 4000
```

(The `richard-router` CLI accepts the same `--host` / `--port` arguments.)

Before exposing the port beyond loopback:

- **Set `RICHARD_ROUTER_API_KEY`** (see above). Auth is off by default; without
  a key, anything that can reach the port can spend your upstream provider keys.
- **Limit the port at the firewall** to your subnet, e.g.
  `sudo ufw allow from 10.88.1.0/24 to any port 4000 proto tcp`.
- **Remember the transport is plain HTTP.** The bearer key and completion
  traffic are unencrypted; keep it on a trusted network or put a
  TLS-terminating reverse proxy in front. Do not forward this port to the
  internet.
- **Use a stable address.** If clients point at an IP, give the host a DHCP
  reservation or a stable hostname; a lease change breaks those configs.

A Hermes client on another machine then uses the LAN URL and sends the key from
its own `.env`:

```yaml
custom_providers:
  - name: richard-router
    base_url: http://10.88.1.14:4000/v1
    api_mode: chat_completions
    key_env: RICHARD_ROUTER_API_KEY   # env var in the CLIENT's .env
    discover_models: false
    models:
      coding:
        context_length: 128000

model:
  provider: custom:richard-router
  default: coding
```

`key_env` names an environment variable in the client's `.env` holding the
router key; an inline `api_key:` works as well. The Docker image already binds
`0.0.0.0`, so whenever its published port is reachable beyond the host, the
same auth and firewall advice applies.

## Hermes profile setup

Create a disposable Hermes profile so this does not affect your main profile:

```bash
hermes profile create routertest --clone
hermes -p routertest config edit
```

Add:

```yaml
custom_providers:
  - name: richard-router
    base_url: http://127.0.0.1:4000/v1
    api_mode: chat_completions
    discover_models: false
    models:
      coding:
        context_length: 128000

model:
  provider: custom:richard-router
  default: coding
```

Test:

```bash
hermes -p routertest chat -Q -q 'Reply exactly: ROUTER-OK'
```

If inbound auth is enabled, add `key_env: RICHARD_ROUTER_API_KEY` (or an inline `api_key:`) to the provider entry and put the key in the profile's `.env`; otherwise Hermes gets `401 unauthorized`.

## Failover policy

Transport retries (when enabled):

- timeout
- connection error

### `failover.retry_on_status` — three states

| Config | Meaning |
|--------|---------|
| **Field omitted** | Default status set (408, 409, 429, 500, 502, 503, 504) **plus** blanket 5xx (e.g. 599 still fails over). |
| **Explicit list** | **Only** listed statuses are retryable. No blanket 5xx inheritance. |
| **Explicit `[]`** | No HTTP statuses are retryable (timeouts/connection errors still follow their flags). |

**Compatibility note:** Existing configs that set an explicit list no longer treat
unlisted 5xx (505, 599, …) as retryable. To keep historical “any 5xx fails over”
behavior, **omit** `retry_on_status` entirely. Copying `config/router.example.yaml`
as-is uses the explicit list (strict-list semantics).

It does not fail over on normal caller/configuration errors like:

- 400 bad request
- 401 bad API key
- 403 forbidden
- malformed request/tool schema

That keeps real configuration problems visible instead of hiding them behind a
fallback.

The circuit breaker is enabled by default. Retryable upstream failures open a
provider/model circuit after five consecutive failures, skip it for 30 seconds,
then allow one half-open probe. Only a successful 2xx probe closes the
circuit; a non-2xx probe (retryable failure or non-retryable 4xx) leaves the
breaker open and re-arms the cooldown, so the next request continues to skip
the primary. Caller/configuration errors such as 400/401/403/422 do not open
the breaker while it is closed. See
`docs/decisions/2026-07-18-half-open-requires-2xx.md`.

## Load balancing

Upstreams can be grouped into **priority tiers** and distributed by **weight**
within each tier. This replaces the simple list-order fallback with a true
load-balanced pool.

### Priority tiers

Each upstream has a `priority` field (integer, default `1`, lower = higher
priority). Upstreams are grouped by priority into tiers, and tiers are tried in
ascending order. Only after every upstream in tier 1 has been exhausted does
the router try tier 2.

```yaml
upstreams:
  # Tier 1 — tried first
  - name: primary
    ...
    priority: 1

  # Tier 2 — only tried if all tier-1 upstreams are down
  - name: backup
    ...
    priority: 2
```

### Weighted distribution

Within a tier, traffic is distributed by `weight` (integer, default `100`,
minimum `1`). A weight of 70 gets 70% of requests, a weight of 30 gets 30%.

```yaml
upstreams:
  - name: nvidia-glm
    priority: 1
    weight: 70    # 70% of requests

  - name: openrouter-glm
    priority: 1
    weight: 30    # 30% of requests
```

If all upstreams in a tier have the same weight (including the default of 100),
the router falls back to deterministic list-order iteration — the same behavior
as the original router. You only get load balancing when you set different
weights.

### Putting it together

```yaml
upstreams:
  # Tier 1 — load-balanced pool (70/30 split)
  - name: nvidia-glm
    provider: nvidia
    model: z-ai/glm-5.2
    priority: 1
    weight: 70

  - name: openrouter-glm
    provider: openrouter
    model: z-ai/glm-5.2
    priority: 1
    weight: 30

  # Tier 2 — fallback, only used if both tier-1 upstreams are down
  - name: deepseek-backup
    provider: deepseek
    model: deepseek-chat
    priority: 2
    weight: 100
```

When a circuit breaker opens for an upstream, it is removed from the active
pool until the circuit closes.  The remaining upstreams in the same tier
continue to share traffic proportionally.  When every upstream in a tier is
unavailable, the router falls through to the next priority tier.

## Streaming

Streaming requests are passed through. Failover can happen before the upstream
stream is accepted. Once an upstream starts returning a stream, the router does
not switch mid-answer because that would corrupt the response. The router rewrites
SSE `model` fields back to the virtual model name before forwarding chunks.

## Diagnostics

By default, `richard-router` does not return the real upstream provider/model to
the client. For local smoke tests only, set:

```yaml
observability:
  expose_upstream_header: true
```

That adds `x-richard-router-upstream` to responses so you can prove which
upstream handled a request. Leave it false for normal Hermes use.

The router emits server-side decision logs for chat-completion routing by
default. Records include metadata only: virtual model, selected upstream,
status/outcome, stream flag, and failed-attempt summaries. Request and response
message bodies are never logged, and every record passes through redaction before
emission. Set `observability.decision_log_enabled: false` to silence these logs.
For streaming requests, a logged `success` means an upstream was selected and
returned 2xx headers; it does not prove the whole stream body completed.

## Contributing and SmactorIO

Humans and coding agents must read [CONTRIBUTING.md](CONTRIBUTING.md) before creating an issue or pull request. It defines the repository checks, autonomous path boundary, protected files, and documentation expectations.

To request autonomous work, open a [new SmactorIO task](https://github.com/leonbreukelman/richard-router/issues/new?template=smactorio-task.yml). The tracked source is the [SmactorIO task form](.github/ISSUE_TEMPLATE/smactorio-task.yml), and `CONTRIBUTING.md` provides the exact authorized-maintainer CLI and label-readback path. The form applies only `smactorio` for maintainer triage. After confirming that the task is bounded and low-risk, a maintainer adds `autonomy:ready` and `risk:low`; all three labels are required before SmactorIO can consider the issue. Labels do not bypass the remaining safety, review, secret-scanning, or CI gates.

## Development

```bash
uv sync --all-groups
uv run pytest -v
uv run ruff check .
```

Run a bounded live smoke using your local environment keys:

```bash
uv run dotenv -f ~/.hermes/.env run -- python scripts/live_smoke.py --config config/router.example.yaml
```

The live smoke sends tiny prompts and prints only provider/model/upstream status,
not secrets.

## Config guardrails

- **Validate before starting:** `uv run python -m richard_router.main validate --config config/router.yaml` parses and validates the config and prints any problems. Run this after editing the config to catch errors before they surface as a server 500.
- **YAML tabs are rejected at commit time:** a pre-commit hook (`scripts/git-hooks/pre-commit`) blocks tabs in any staged `.yaml`/`.yml` file, because YAML forbids tab indentation and a single tab causes a parse failure at startup. Install it once after cloning:

  ```bash
  ln -sf ../../scripts/git-hooks/pre-commit .git/hooks/pre-commit
  ```

- **Malformed config fails safe at runtime:** if the config cannot be parsed or validated, the server still starts and answers every route with a `503` containing the specific error (e.g. the line/column of a tab) instead of crashing with an unhelpful traceback. Fix the config and restart.
