# Development Setup

## Prerequisites

- **Python 3.11+**
- **Node.js 18+** (for frontend)
- **OpenAI API Key** (required — for LLM reasoning + embeddings)
- **KIPRISplus API Key** (optional — for external patent search, issued via [Korea Public Data Portal](https://www.data.go.kr/))

## Backend Setup

### 1. Clone and create virtual environment

```bash
git clone https://github.com/PatentTRIZbasedAI20260226110030/Patent-GPT.git
cd Patent-GPT

python3 -m venv .venv
source .venv/bin/activate
```

### 2. Install dependencies

```bash
pip install -e ".[dev]"
```

### 3. Configure environment

```bash
cp .env.example .env
```

Edit `.env` and add your API key:

```env
OPENAI_API_KEY=sk-...                  # Required
KIPRIS_API_KEY=...                     # Optional
```

See `.env.example` for all available settings. Configuration is loaded via `app/config.py` using `pydantic-settings`.

### 4. Ingest patent data

```bash
python scripts/ingest_patents.py "키워드" --max 100
```

This fetches patent data from KIPRISplus and stores it in ChromaDB at `data/chromadb/`.

### 5. Run the backend

```bash
uvicorn app.main:app --reload
```

Server starts at `http://localhost:8000`. API docs at `http://localhost:8000/docs`.

## Frontend Setup

### 1. Install dependencies

```bash
cd frontend
npm install
```

### 2. Configure environment

```bash
cp .env.example .env.local
```

Key variable:

```env
NEXT_PUBLIC_API_URL=http://localhost:8000
```

### 3. Run the frontend

```bash
npm run dev
```

Opens at `http://localhost:3000`.

## Testing

```bash
# Backend — 88 tests
pytest
pytest tests/test_patent_service.py     # Single file
pytest -k "test_generate"               # Pattern match

# Frontend
cd frontend
npm run build    # Type check + build
npm run lint     # ESLint
```

## Linting

```bash
# Backend (Ruff) — Python 3.11+, 100-char lines, rules E/F/I/W
ruff check .
ruff check . --fix

# Frontend (ESLint)
cd frontend && npm run lint
```

## Storage

| Directory | Purpose | Git |
| :-- | :-- | :--: |
| `data/chromadb/` | ChromaDB vector store | gitignored |
| `data/drafts/` | Generated DOCX patent drafts | gitignored |
| `data/triz_principles.json` | 40 TRIZ inventive principles | checked in |
| `data/triz_contradiction_matrix.json` | 39×39 Altshuller matrix | checked in |

## Quick Reference

| Task | Command |
| :-- | :-- |
| Activate virtualenv | `source .venv/bin/activate` |
| Run backend | `uvicorn app.main:app --reload` |
| Run frontend | `cd frontend && npm run dev` |
| Run all tests | `pytest` |
| Lint backend | `ruff check .` |
| Lint frontend | `cd frontend && npm run lint` |
| Ingest patents | `python scripts/ingest_patents.py "키워드" --max 100` |
