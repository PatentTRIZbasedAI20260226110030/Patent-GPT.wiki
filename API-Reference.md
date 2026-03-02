# API Reference

**Base URL:** `http://localhost:8000`

**API contract source of truth:** `app/api/schemas/` (request/response Pydantic models)

---

## `GET /api/v1/health`

Health check endpoint.

**Response:**

```json
{ "status": "healthy", "version": "0.1.0" }
```

---

## `POST /api/v1/patent/generate`

Full pipeline execution (blocking). Runs all 8 LangGraph nodes and returns the complete result.

### Request

| Field | Type | Required | Default | Description |
| :-- | :-- | :--: | :-- | :-- |
| `problem_description` | `string` | Yes | — | Technical contradiction or problem to solve (min 1 char) |
| `technical_field` | `string` | No | `null` | Technical domain (e.g., "전자기기", "의료기기") |
| `max_evasion_attempts` | `int` | No | `3` | Max evasion redesign iterations (range: 1–5) |

**Minimal request:**

```json
{
  "problem_description": "발열은 줄이고 싶지만 두께는 얇아야 한다"
}
```

**Full request:**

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
    "title": "...",
    "abstract": "...",
    "background": "...",
    "problem_statement": "...",
    "solution": "...",
    "claims": ["...", "...", "..."],
    "effects": "..."
  },
  "triz_principles": [
    {
      "number": 1,
      "name_ko": "분할",
      "name_en": "Segmentation",
      "description": "...",
      "matching_score": 0.92
    }
  ],
  "similar_patents": [
    {
      "title": "...",
      "abstract": "...",
      "similarity_score": 0.68,
      "patent_number": "..."
    }
  ],
  "reasoning_trace": [
    "[TRIZ 분류] ...",
    "[선행기술 조사] ...",
    "[아이디어 생성] ...",
    "[완료] ..."
  ],
  "draft_id": "patent_draft_ab12cd34",
  "novelty_score": 0.67,
  "threshold": 0.5,
  "docx_download_url": "data/drafts/patent_draft_ab12cd34.docx"
}
```

### Validation Errors

Empty `problem_description` returns `422 Unprocessable Entity`.

---

## `POST /api/v1/patent/generate/stream`

SSE (Server-Sent Events) endpoint for step-by-step pipeline progress.

### Request

Same as `/generate`.

### Response (SSE events)

Each event reports the current pipeline step:

```
data: {"current_step": "classify_triz", "status": "in_progress"}

data: {"current_step": "search_internal", "status": "in_progress"}

data: {"current_step": "evaluate_context", "status": "in_progress"}

data: {"current_step": "generate_idea", "status": "in_progress"}

data: {"current_step": "evaluate_novelty", "status": "in_progress"}

data: {"current_step": "draft_patent", "status": "in_progress"}

data: {"current_step": "done", "status": "completed", "result": { ... }}
```

The final event includes the full `PatentGenerateResponse` in the `result` field.

---

## `POST /api/v1/patent/search`

Standalone prior art search without running the full pipeline.

### Request

| Field | Type | Required | Default | Description |
| :-- | :-- | :--: | :-- | :-- |
| `query` | `string` | Yes | — | Search query (min 1 char) |
| `top_k` | `int` | No | `5` | Number of results to return (range: 1–50) |

```json
{
  "query": "방열 구조",
  "top_k": 10
}
```

### Response

```json
{
  "results": [
    {
      "title": "...",
      "abstract": "...",
      "similarity_score": 0.85,
      "patent_number": "..."
    }
  ]
}
```

---

## `GET /api/v1/patent/{draft_id}/docx`

Download a generated patent draft as a DOCX file.

### Parameters

| Parameter | Description |
| :-- | :-- |
| `draft_id` | The draft identifier from `PatentGenerateResponse.draft_id` |

### Response

- **Success:** DOCX file download (`application/vnd.openxmlformats-officedocument.wordprocessingml.document`)
- **Not found:** `404 Not Found`

### Example

If `docx_download_url` is `data/drafts/patent_draft_ab12cd34.docx`, use:

```
GET /api/v1/patent/patent_draft_ab12cd34/docx
```

---

## `POST /api/v1/admin/ingest`

Trigger patent ingestion from KIPRISplus into ChromaDB.

### Parameters

| Field | Type | Description |
| :-- | :-- | :-- |
| `keyword` | `string` | Search keyword for KIPRISplus |
| `max_results` | `int` | Maximum patents to ingest |

---

## Pydantic Schemas

### PatentGenerateRequest

```python
class PatentGenerateRequest(BaseModel):
    problem_description: str    # min_length=1
    technical_field: str | None = None
    max_evasion_attempts: int = 3  # ge=1, le=5
```

### PatentGenerateResponse

```python
class PatentGenerateResponse(BaseModel):
    patent_draft: PatentDraft
    triz_principles: list[TRIZPrinciple]
    similar_patents: list[SimilarPatent]
    reasoning_trace: list[str]
    draft_id: str | None = None
    novelty_score: float | None = None
    threshold: float | None = None
    docx_download_url: str | None = None
```

### PatentSearchRequest / PatentSearchResponse

```python
class PatentSearchRequest(BaseModel):
    query: str       # min_length=1
    top_k: int = 5   # ge=1, le=50

class PatentSearchResponse(BaseModel):
    results: list[SimilarPatent]
```
