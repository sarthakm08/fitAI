# Personalized AI Fitness & Nutrition Coach with 3D Body Modeling

> **Non-Medical Disclaimer**: This platform provides educational fitness, nutrition, and estimated 3D body-visualization insights only. It is **not** a medical device, diagnostic service, or substitute for licensed medical, clinical dietetic, or physical therapy advice.

## Monorepo Architecture

```text
/
├── apps/
│   ├── web/            # Phase 1: React + TypeScript + Vite + React Three Fiber (3D GLB viewer)
│   └── mobile/         # Phase 2: Mobile client (React Native / Expo target)
├── services/
│   ├── api/            # FastAPI backend, Metrics Engine, Safety Layer, Recommendation Engine, DB & Jobs
│   └── ml/             # 3D Body Model Service, photo quality checks, provider adapters & GLB generator
├── packages/
│   └── shared/         # Canonical domain JSON schemas & TypeScript contracts
├── infra/              # Docker Compose (Postgres, Redis, MinIO, API, Web) & Dockerfiles
└── .github/workflows/  # CI pipeline (backend tests + coverage, ML tests, LLM evals, web build)
```

## Phase 1 Quickstart (Zero-Key Local Mode)

Everything in Phase 1 runs locally **without** paid API keys or Docker using SQLite, local encrypted biometric storage, an in-process async task runner, a deterministic mock LLM provider, and a local parametric `.glb` body mesh generator.

### 1. Environment Setup
```bash
cp .env.example .env
```

### 2. Backend & ML Setup (Python via `uv`)
```bash
cd services/api
uv sync --extra dev
uv run pytest --cov=app --cov-report=term-missing
```

And for the 3D ML service tests:
```bash
cd services/ml
uv sync --extra dev
uv run pytest
```

### 3. Run API Server
```bash
cd services/api
uv run uvicorn app.main:app --reload --port 8000
```
OpenAPI docs are served at `http://localhost:8000/docs`.

### 4. Run Web Dashboard
```bash
cd apps/web
npm install
npm run dev
```
Open `http://localhost:5173`.

### 5. Docker Compose (Containerized Parity)
```bash
docker compose -f infra/docker-compose.yml up --build
```
# fitAI
