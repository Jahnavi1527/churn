# ChurnSaaS MVP

A full-stack SaaS application that predicts customer churn using an XGBoost model.

**Stack:** FastAPI · PostgreSQL · SQLAlchemy (async) · XGBoost · Streamlit · Docker

---

## Quick Start

### Prerequisites
- Docker ≥ 24 and Docker Compose (v2, bundled with Docker Desktop)

### 1. Clone & configure

```bash
git clone <repo-url>
cd churn-saas-mvp
cp .env.example .env
```

Edit `.env` and set a strong `SECRET_KEY`:
```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

### 2. Build & run

```bash
docker compose up --build
```

The first build takes 3–5 minutes (installs ML deps and trains the model).

| Service  | URL                        |
|----------|---------------------------|
| Frontend | http://localhost:8501      |
| API docs | http://localhost:8000/docs |
| Health   | http://localhost:8000/health |

### 3. Create an account

Open http://localhost:8501, go to the **Sign Up** tab and register.

### 4. Stop

```bash
docker compose down          # keep volumes
docker compose down -v       # also remove DB + model volumes
```

---

## Project Structure

```
.
├── backend/              # FastAPI application
│   ├── api/              #   auth.py, predict.py
│   ├── core/             #   config, security (JWT + bcrypt)
│   ├── db/               #   SQLAlchemy models, async session
│   └── schemas/          #   Pydantic schemas
├── ml/                   # ML pipeline
│   ├── train.py          #   XGBoost training
│   └── predict.py        #   Inference helpers
├── frontend/             # Streamlit UI
│   └── app.py
├── data/
│   └── generate_dataset.py  # Generates synthetic churn.csv
├── Dockerfile.backend
├── Dockerfile.frontend
├── docker-compose.yml
├── requirements-backend.txt
├── requirements-frontend.txt
└── .env.example
```

---

## API Endpoints

| Method | Path            | Auth | Description                  |
|--------|-----------------|------|------------------------------|
| POST   | /auth/signup    | —    | Register, returns JWT        |
| POST   | /auth/login     | —    | Login, returns JWT           |
| POST   | /predict        | JWT  | Single customer prediction   |
| POST   | /batch_predict  | JWT  | CSV batch prediction         |
| GET    | /health         | —    | Liveness check               |

Interactive docs: http://localhost:8000/docs

---

## Local Development (without Docker)

```bash
# 1. Create venv
python -m venv .venv && source .venv/bin/activate

# 2. Install deps
pip install -r requirements-backend.txt
pip install -r requirements-frontend.txt

# 3. Start Postgres (requires Docker)
docker run -d --name churndb -p 5432:5432 \
  -e POSTGRES_USER=churn -e POSTGRES_PASSWORD=churn -e POSTGRES_DB=churndb \
  postgres:16-alpine

# 4. Set env vars
export DATABASE_URL=postgresql+asyncpg://churn:churn@localhost:5432/churndb
export SECRET_KEY=dev-secret-key-change-me
export MODEL_DIR=./models
export STORAGE_DIR=./storage
export TRAIN_DATA=./data/churn.csv

# 5. Generate dataset & train
python data/generate_dataset.py
python -m ml.train ./data/churn.csv

# 6. Run backend
uvicorn backend.main:app --reload --port 8000

# 7. Run frontend (new terminal, same env vars)
API_URL=http://localhost:8000 streamlit run frontend/app.py
```

---

## Environment Variables

| Variable      | Default                                          | Description                    |
|---------------|--------------------------------------------------|--------------------------------|
| `SECRET_KEY`  | `changeme-in-production-32chars!!`               | JWT signing key — **change this** |
| `DATABASE_URL`| `postgresql+asyncpg://churn:churn@db:5432/churndb` | Async Postgres URL            |
| `MODEL_DIR`   | `/app/models`                                    | Where model artefacts are saved |
| `STORAGE_DIR` | `/app/storage`                                   | Batch result CSV output dir    |
| `TRAIN_DATA`  | `/app/data/churn.csv`                            | Training dataset path          |
| `API_URL`     | `http://backend:8000`                            | Backend URL (used by frontend) |
| `USE_S3`      | `false`                                          | Enable S3 storage (optional)   |

See `.env.example` for all available variables.
