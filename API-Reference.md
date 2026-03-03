# API Reference

**Base URL:** `http://localhost:8000`

**API contract source of truth:** `app/api/schemas/` (Pydantic models)

---

## `GET /api/v1/health`

Health check.

```json
{ "status": "healthy", "version": "0.1.0" }
```

---

## `POST /api/v1/patent/generate`

Full 8-node LangGraph pipeline (blocking).

### Request

| Field | Type | Required | Default | Description |
| :-- | :-- | :--: | :-- | :-- |
| `problem_description` | `string` | Yes | — | Problem to solve (min 1 char) |
| `technical_field` | `string` | No | `null` | Technical domain (e.g., "전자기기") |
| `max_evasion_attempts` | `int` | No | `3` | Max evasion iterations (1–5) |

```json
{
  "problem_description": "기기를 얇게 유지하면서 발열을 줄여야 한다",
  "technical_field": "전자기기",
  "max_evasion_attempts": 3
}
```

### Response

```json
{
  "patent_draft": {
    "title": "...", "abstract": "...", "background": "...",
    "problem_statement": "...", "solution": "...",
    "claims": ["..."], "effects": "..."
  },
  "triz_principles": [{ "number": 1, "name_ko": "분할", "matching_score": 0.92 }],
  "similar_patents": [{ "title": "...", "similarity_score": 0.68 }],
  "reasoning_trace": ["[TRIZ 분류] ...", "[완료] ..."],
  "draft_id": "patent_draft_ab12cd34",
  "novelty_score": 0.67,
  "threshold": 0.5,
  "docx_download_url": "data/drafts/patent_draft_ab12cd34.docx"
}
```

Validation: empty `problem_description` → `422`.

---

## `POST /api/v1/patent/generate/stream`

SSE endpoint for step-by-step pipeline progress. Same request as `/generate`.

```
data: {"current_step": "classify_triz", "status": "in_progress"}
data: {"current_step": "search_internal", "status": "in_progress"}
data: {"current_step": "done", "status": "completed", "result": { ... }}
```

---

## `POST /api/v1/patent/search`

Standalone prior art search.

| Field | Type | Required | Default | Description |
| :-- | :-- | :--: | :-- | :-- |
| `query` | `string` | Yes | — | Search query (min 1 char) |
| `top_k` | `int` | No | `5` | Results to return (1–50) |

```json
{ "query": "방열 구조", "top_k": 10 }
```

---

## `GET /api/v1/patent/{draft_id}/docx`

Download generated DOCX. Returns `404` if file not found.

---

## `POST /api/v1/admin/ingest`

Trigger KIPRISplus → ChromaDB ingestion.

| Field | Type | Description |
| :-- | :-- | :-- |
| `keyword` | `string` | Search keyword for KIPRISplus |
| `max_results` | `int` | Maximum patents to ingest |
