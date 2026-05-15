# OpenClaw Free Model Lab

Production-oriented Next.js app plus a tiny Node CLI helper for comparing **free, local, and limited free-tier** AI models when learning [OpenClaw](https://github.com/openclaw/openclaw). Nothing here requires paid APIs to explore the catalog — optional rows explicitly marked **upgrade path only** flag proprietary paid stacks.

## What this project does

- **Model directory** — searchable, filterable, sortable grid with RAM/VRAM estimates, provider compatibility flags, qualitative scores (tools, JSON, coding, agents, browser automation, RAG), and OpenClaw-focused ratings.
- **Detail pages** — plain-language guidance, env snippets, limitation callouts, and maturity hints (`learning`, `prototyping`, `production`).
- **Setup wizard** — four-step recommender that narrows catalog rows by hardware profile + agent goal.
- **Setup guides** — OpenClaw installer/onboarding, Ollama commands, per-provider API notes with curl probes.
- **REST JSON API** — `GET /api/models` with the same query knobs as the UI filters; `GET /api/models/[id]` for a single record.

## Why free / local models matter

- **Privacy & control** — Air-gapped or on-prem inference avoids shipping prompts to third parties.
- **Predictable spend** — Electricity beats surprise token bills while iterating on agents.
- **Pedagogy** — Smaller models surface failure modes early (weak JSON, hallucinated tools) which accelerates prompt/tool design skills.

## Architecture

```mermaid
flowchart LR
  subgraph Client
    UI[Next.js App Router pages]
  end
  subgraph Server
    API[Route handlers /api/models]
    Catalog[src/data/models.json seed]
  end
  UI --> API
  API --> Catalog
  UI --> Catalog
  CLI[scripts/models-summary.mjs] --> Catalog
```

The UI imports the JSON bundle at build time; the REST endpoints reuse the same loader. Swap `src/data/models.json` to extend the catalog, then rebuild (Docker images cache the compiled bundle).

## Requirements

- Node.js **20+** (validated on Node 22 / npm 10)
- Modern browser for the UI
- Linux-first scripts (should work on macOS with minimal changes)

## Install

```bash
git clone <your-fork-or-mirror>/openclaw-free-model-lab.git
cd openclaw-free-model-lab
chmod +x scripts/setup-linux.sh
./scripts/setup-linux.sh   # installs deps + copies .env.example → .env.local when absent
```

Manual equivalent:

```bash
npm install
cp .env.example .env.local   # optional template for future integrations
```

## Run locally

```bash
npm run dev
# http://localhost:3000
```

Production mode:

```bash
npm run build
npm run start
```

## Run with Docker

```bash
docker compose up --build
# browse http://localhost:3000
```

The container runs the Next.js **standalone** bundle (`Dockerfile`). Rebuild after editing `src/data/models.json` because the catalog is compiled into the server bundle.

### Docker Compose notes

- Default publish port: **3000**
- No secrets are injected by default — add env vars only if you extend the app to proxy providers server-side

## CLI helper (catalog dump)

```bash
npm run models:summary        # human-readable lines
npm run models:json           # pretty-printed JSON
./scripts/models-summary.mjs  # direct execution (chmod +x applied in setup script)
```

## How to add API keys

1. Copy `.env.example` → `.env.local` for experiments **outside** this repo’s defaults.
2. Paste vendor keys **only** into ignored env files — never commit secrets.
3. Provider-specific variables appear in each guide (`/providers/*`) and in `.env.example`.

This lab’s UI **does not** call third-party LLM APIs directly — keys are documented for OpenClaw host environments.

## Install OpenClaw

```bash
curl -fsSL https://openclaw.ai/install.sh | bash
openclaw onboard --install-daemon
```

Official references:

- [Install docs](https://github.com/openclaw/openclaw/blob/main/docs/install/index.md)
- [Getting started](https://github.com/openclaw/openclaw/blob/main/docs/start/getting-started.md)
- [Model providers concept](https://github.com/openclaw/openclaw/blob/main/docs/concepts/model-providers.md)

Deep dives live at `/setup/openclaw` inside this app.

## Use Ollama with OpenClaw

1. Install Ollama using upstream Linux instructions — see `/setup/ollama`.
2. Pull starter weights such as `ollama pull qwen3:8b`.
3. During `openclaw onboard`, pick the local / Ollama provider path and align base URLs (`http://127.0.0.1:11434` by default).
4. Cross-check [Ollama’s OpenClaw integration doc](https://docs.ollama.com/integrations/openclaw).

## Use OpenRouter / Gemini / Groq with OpenClaw

| Provider    | Env var (typical)      | In-app guide              |
| ----------- | ---------------------- | ------------------------- |
| Gemini      | `GEMINI_API_KEY`       | `/providers/gemini`       |
| OpenRouter  | `OPENROUTER_API_KEY`   | `/providers/openrouter`   |
| Groq        | `GROQ_API_KEY`         | `/providers/groq`         |
| Hugging Face| `HF_TOKEN`             | `/providers/huggingface`  |
| Together.ai | `TOGETHER_API_KEY`     | `/providers/together`     |

Each guide lists curl smoke tests and upgrade caveats.

## Beginner recommended stack

1. OpenClaw CLI + onboarding wizard (`openclaw onboard --install-daemon`).
2. Ollama locally with **Qwen3 8B** + **DeepSeek-R1 8B** for complementary strengths.
3. **Gemini 2.5 Flash** free tier for cloud bursts when local VRAM is saturated.
4. **OpenRouter** free-rate models for breadth without hosting every checkpoint.
5. Track experiments with this repo’s JSON catalog (`src/data/models.json`).

## Production upgrade path

- Move from CPU-only Ollama quantizations to larger GPU-hosted tiers or managed APIs with SLAs.
- Introduce observability (latency, token usage, tool success rate) before relying on automation loops.
- Vendor rows such as OpenAI GPT-4o mini appear **only** as explicitly labeled upgrade comparisons inside `models.json`.
- Review Together.ai / HF billing dashboards — trials are **not** unlimited free inference.

## Troubleshooting

| Symptom                  | Mitigation                                                                 |
| ------------------------ | ---------------------------------------------------------------------------- |
| `npm install` slow       | Use a local npm mirror or Artifactory proxy in CI                           |
| Docker build fails dep   | Ensure BuildKit enabled; rerun `docker compose build --no-cache`             |
| Empty tables             | Confirm `src/data/models.json` parses — run `npm run models:json`           |
| Wizard suggests nothing  | Loosen hardware filters or switch to cloud mode — VPS tier assumes CPU-only |
| High latency locally     | Prefer smaller tags, reduce context length, close competing GPU workloads    |

## REST API examples

```bash
curl -s http://localhost:3000/api/models?deployment=local | jq '.count'
curl -s http://localhost:3000/api/models/qwen3-8b | jq '.name'
```

## Screenshots (placeholders)

Capture these once the UI is themed to your liking:

| Location                    | Suggested capture                         |
| --------------------------- | ----------------------------------------- |
| `docs/screenshots/home.png` | Hero + quick links                        |
| `docs/screenshots/models.png` | Directory filters + table               |
| `docs/screenshots/wizard.png` | Wizard step 4 recommendations          |

Add files under `docs/screenshots/` alongside this README when ready.

## Extending the catalog

1. Edit `src/data/models.json` — follow the existing schema in `src/lib/types.ts`.
2. Run `npm run build` (or rely on `next dev` HMR) to validate JSON import.
3. Update qualitative scores thoughtfully — they drive wizard ranking.

## License

MIT — see intention: educational use. Verify upstream model licenses separately from this UI.
