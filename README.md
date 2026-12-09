<h1 align="center">Lethe · 忘川</h1>

<p align="center">
  <strong>A long-term memory lifecycle service for AI agents.</strong><br>
  Agents collect raw observations by day. An explicit dream phase decides what to consolidate — and what to let go — by night.
</p>

<p align="center">
  <b>English</b> · <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/backend-FastAPI-0f766e?style=flat-square" alt="FastAPI" />
  <img src="https://img.shields.io/badge/frontend-React_%2B_Vite-0f172a?style=flat-square" alt="React + Vite" />
  <img src="https://img.shields.io/badge/storage-SQLite-2563eb?style=flat-square" alt="SQLite" />
  <img src="https://img.shields.io/badge/deploy-Docker_Compose-2496ed?style=flat-square" alt="Docker Compose" />
</p>

<p align="center">
  <img src="docs/images/frontend-hero.png" alt="Lethe — neural constellation memory observatory" width="920" />
</p>

## What it is

Most agent memory systems fail the same way: they store everything indiscriminately and recall stale fragments as if they were still true.

Named after the river of forgetfulness, **Lethe** is a self-hosted full-stack reference implementation that treats agent memory as a **governed lifecycle** — where forgetting and pruning matter just as much as storing:

| | What it does | Why it matters |
|---|---|---|
| **Observation Intake** | Accepts raw signals (`Observation`) from chats, tool runs, incidents, and workflows. | Writing observations is cheap; agents should record freely without polluting long-term context. |
| **Dream Consolidation** | Runs an explicit `DreamRun` that clusters unprocessed signals by scope and type, creates or reinforces memories, refreshes freshness, and archives stale ones. | Consolidation is a governance layer: every change is recorded as an auditable `DreamMutation`. |
| **Curated Recall & Observatory** | Serves scoped context via `/api/retrieve-context` and visualizes observations, memories, and dream runs as an interactive neural constellation. | Future agent sessions inherit structured context (`user`, `feedback`, `project`, `reference`) instead of raw logs. |

## How it works

```text
Agent Sessions / Tools
  --> POST /api/observations      (cheap raw signal intake)
    --> POST /api/dream-runs      (cluster, reinforce, refresh freshness, archive stale)
      --> Durable Memory Graph    (user · feedback · project · reference + mutation audit)
        --> POST /api/retrieve-context  (scoped recall for future sessions)
```

Core entities:

- **`Observation`** — raw signal emitted during an agent run or workflow.
- **`Memory`** — durable cross-session context scoped by `scope_type`, `scope_id`, and memory type (`user`, `feedback`, `project`, `reference`).
- **`DreamRun`** — a consolidation pass over pending observations.
- **`DreamMutation`** — the append-only record of what a dream run created, reinforced, or archived.

On first startup, the backend seeds a realistic demo dataset (user preferences, project constraints, references, and pending observations) so you can inspect the constellation, trigger a dream run, and test recall immediately.

## Try it

### One-command Docker Compose

```bash
git clone https://github.com/GavinWu326/lethe.git
cd lethe
docker compose up --build
```

- Web UI: `http://localhost:3001` (Nginx proxies `/api` to the backend)
- API & OpenAPI docs: `http://localhost:8000/docs`

### Local development

**Backend** (Python 3.10+):

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

**Frontend** (Node.js 18+):

```bash
cd frontend
npm install
npm run dev
```

Frontend runs at `http://localhost:5173`. To point at a custom backend URL:

```bash
VITE_API_BASE_URL=http://localhost:8000/api npm run dev
```

**Tests:**

```bash
cd backend
pytest
```

Covers seed-data initialization, scoped context retrieval, manual dream consolidation, constellation payload assembly, and observation ingestion.

## API

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/health` | Service liveness check |
| `GET` | `/api/overview` | Aggregate counts across observations, memories, and dream runs |
| `GET` / `POST` | `/api/observations` | List or ingest raw observations |
| `GET` | `/api/memories` | List durable memories (filter by `scope_type`, `scope_id`, `status`) |
| `GET` | `/api/memories/{id}` | Inspect a single durable memory |
| `POST` | `/api/retrieve-context` | Scoped memory recall for downstream agent prompts |
| `GET` / `POST` | `/api/dream-runs` | List consolidation runs or trigger a manual dream pass |
| `GET` | `/api/dream-runs/{id}` | Inspect a dream run and its recorded mutations |
| `GET` | `/api/constellation` | Graph payload for the neural constellation UI |

## Where it stands

Lethe is a **pre-1.0 reference implementation**. It runs end to end with deterministic rule-based consolidation, SQLite storage, automated tests, and Docker Compose packaging.

What is intentionally not built yet:

- Multi-tenant authentication and RBAC
- Scheduled background dream workers (currently triggered manually via `POST /api/dream-runs`)
- Embedding/hybrid semantic reranking and LLM-assisted synthesis during consolidation
- Human-in-the-loop approval gates for dream mutations

## Layout

```text
backend/
  app/
    main.py                # FastAPI entrypoint, routes, seed-on-boot lifespan
    models.py              # SQLAlchemy models (Observation, Memory, DreamRun, DreamMutation)
    schemas.py             # Pydantic request/response contracts
    services/
      dream_engine.py      # clustering, consolidation, freshness decay, recall, constellation
      seed_data.py         # startup demo dataset
  tests/                   # pytest API test suite
frontend/
  src/
    components/            # HeroDreamscape, NeuralConstellation
    lib/                   # typed API client and domain types
docs/images/               # UI screenshots
docker-compose.yml         # full-stack local deployment (backend + nginx frontend)
```

Tech stack: Python, FastAPI, SQLAlchemy, SQLite, Pytest, React, TypeScript, Vite, Docker.

---

<p align="center">
  <sub>Lethe — a good memory system does not just ask what it can store; it asks what deserves to survive the night.</sub>
</p>
