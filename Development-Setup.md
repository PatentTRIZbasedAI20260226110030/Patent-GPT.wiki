# Development Setup

## Prerequisites

- **Python 3.11+**
- **Node.js** (for frontend)
- **Google API Key** (Gemini 3.0 Flash — required for LLM calls)
- **OpenAI API Key** (for embeddings — optional but recommended)
- **KIPRISplus API Key** (for external patent search fallback — issued via [Korea Public Data Portal](https://www.data.go.kr/))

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

Edit `.env` and fill in your API keys:

```env
GOOGLE_API_KEY=...                      # Required: Gemini 3.0 Flash
OPENAI_API_KEY=sk-...                   # Optional: embeddings (text-embedding-3-small)
KIPRIS_API_KEY=...                      # Optional: KIPRISplus patent search fallback
SIMILARITY_THRESHOLD=0.8               # Evasion loop triggers above this
MAX_EVASION_ATTEMPTS=3                 # Max redesign iterations
RETRIEVAL_TOP_K=20                     # Candidates from hybrid search
RERANK_TOP_K=5                         # Final results after reranking
CHROMA_PERSIST_DIR=./data/chromadb
```

Configuration is loaded via `app/config.py` using `pydantic-settings`.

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

### Backend

```bash
# Run all tests
pytest

# Run a single test file
pytest tests/test_patent_service.py

# Run tests matching a pattern
pytest -k "test_generate"
```

Tests use `asyncio_mode = "auto"` for async test support.

### Frontend

```bash
cd frontend
npm run lint     # ESLint
npm run build    # Type check + build
```

## Linting

### Backend (Ruff)

```bash
ruff check .           # Lint
ruff check . --fix     # Lint with autofix
```

Configuration: Python 3.11+ target, 100-char line length, rules E/F/I/W.

### Frontend (ESLint)

```bash
cd frontend
npm run lint
```

## Storage

| Directory | Purpose | Git |
| :-- | :-- | :--: |
| `data/chromadb/` | ChromaDB vector store | gitignored |
| `data/drafts/` | Generated DOCX patent drafts | gitignored |
| `data/triz_principles.json` | 40 TRIZ inventive principles (static) | checked in |

## Common Tasks

| Task | Command |
| :-- | :-- |
| Activate virtualenv | `source .venv/bin/activate` |
| Run backend (dev) | `uvicorn app.main:app --reload` |
| Run frontend (dev) | `cd frontend && npm run dev` |
| Run all tests | `pytest` |
| Lint backend | `ruff check .` |
| Lint frontend | `cd frontend && npm run lint` |
| Build frontend | `cd frontend && npm run build` |
| Ingest patents | `python scripts/ingest_patents.py "키워드" --max 100` |
