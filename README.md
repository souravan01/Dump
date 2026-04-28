# Signal AI Provenance Dashboard

Signal is a React + Node/Express dashboard for measuring AI code signal in PRs. It ships with deterministic synthetic data and routes PR review digests through a LiteLLM proxy. Models, providers, and routing are managed by that proxy — Signal itself only needs `LITELLM_BASE_URL` and (optionally) `LITELLM_API_KEY`.

## Data Pack

Generated files live in `backend/data`:

- `pr_snapshots.jsonl`: 120 PR lifecycle snapshots.
- `ai_signal_classifications.jsonl`: 5,000+ line-level classification rows.
- `team_service_registry.csv`: 8 teams and 20 services.
- `weekly_org_rollup.csv`: 26 weeks × 8 teams.

Regenerate with:

```bash
node scripts/generate-data.mjs
```

## Local Development

PowerShell may block `npm.ps1`; use `npm.cmd` if that happens.

```bash
cd backend
npm.cmd install
npm.cmd run dev
```

```bash
cd frontend
npm.cmd install
npm.cmd run dev
```

The frontend expects the backend at `http://localhost:3001` unless `VITE_API_BASE_URL` is set.

## Docker

Create `.env` from `.env.example`. To talk to the LiteLLM container baked into the compose stack, leave `LITELLM_BASE_URL=http://localhost:4000` and add the upstream provider keys (`GEMINI_API_KEY` / `ANTHROPIC_API_KEY`) so the proxy can reach the public APIs. To talk to a corporate LiteLLM instead, set `LITELLM_BASE_URL` and `LITELLM_API_KEY` and skip the provider keys.

```bash
copy .env.example .env
docker compose up --build
```

URLs:

- Frontend: `http://localhost:5173`
- Backend: `http://localhost:3001`
- LiteLLM: `http://localhost:4000`
- ADK service: `http://localhost:8002`

The LLM is used only for narrative digest generation. All scoring and synthetic metrics are deterministic.

## Non-Docker deployment (corporate environments)

For environments without Docker, `startup.sh` (Linux / macOS) and `startup.bat` (Windows) install dependencies, build the backend and frontend, and launch the backend, ADK service, and frontend. The scripts do **not** start a LiteLLM proxy — `LITELLM_BASE_URL` in `.env` must point at a reachable proxy.

Prerequisites: Node.js 18+ with `npm`, and Python 3.12.x on PATH. The scripts create a local virtual environment at `.venv/` for the ADK service.

```bash
# Linux / macOS
cp .env.example .env
# edit .env — set LITELLM_BASE_URL and (if needed) LITELLM_API_KEY
./startup.sh
```

```bat
:: Windows
copy .env.example .env
startup.bat
```

### Pointing at the LiteLLM proxy

Whether the proxy is local, on another host, or a corporate gateway, set its URL and bearer token in `.env`:

```
LITELLM_BASE_URL=https://internal.corp/litellm
LITELLM_API_KEY=sk-litellm-...
```

The settings panel (gear icon) lists models by hitting `/v1/models` on the configured proxy, so whatever the proxy exposes is what users can pick.

If the proxy presents a self-signed or private-CA TLS certificate, choose one of:

- **Preferred** — point Node at the corporate CA bundle:

  ```
  NODE_EXTRA_CA_CERTS=/path/to/corporate-ca.pem
  ```

- **Escape hatch** — disable certificate verification for all outbound HTTPS from the backend:

  ```
  LITELLM_SSL_VERIFY=false
  ```

  This sets `NODE_TLS_REJECT_UNAUTHORIZED=0` for the Node process and logs a warning at boot. Use only when you cannot obtain the CA bundle.

If you need a LiteLLM proxy on this host as well, run it via `docker compose up litellm` (the docker-compose stack still includes one) or invoke `litellm --config litellm/config.yaml --port 4000` directly — the startup scripts deliberately stay out of that.

## ADK Ingestion

The `adk-service` container runs a Google ADK PR signal classifier agent and a separate explanation agent. Both invoke the ADK `Runner` at request time when a Google API key is available:

1. **Classifier agent** (`pr_signal_classifier`): receives the PR diff, calls the deterministic `classify_diff` function tool exactly once, and returns the structured response. The deterministic scores stay authoritative — the agent run proves the ADK pipeline is exercised end-to-end. Falls back to direct deterministic invocation when ADK is unavailable, with `agent_provider` set to `deterministic-fallback` so the UI can show that explicitly.
2. **Explanation agent** (`pr_signal_explainer`): adds a 3–5 sentence narrative on top of the deterministic result without changing scores.

The two-stage classification pipeline is:

1. Parse submitted PR unified diff and classify added ranges using structural, naming, comment, and optional Copilot telemetry proxies.
2. Compare submitted added lines against the merge diff to compute AI-signal survival.

The frontend "ADK ingestion" tab calls `POST /api/ingestion/classify-diff` through the Node backend; the panel header shows the agent provider and model so you can confirm the agent ran.
