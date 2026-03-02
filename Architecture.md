# Architecture

## Overview

Patent-GPT uses an **All-in-LangGraph** architecture with 8 nodes and 3 conditional edges. The entire patent generation pipeline is modeled as a single LangGraph state machine. FastAPI routes trigger the pipeline via `PatentPipeline` (`app/services/reasoning_agent.py`).

## System Diagram

```text
┌──────────────────────────────────────────────────────────────┐
│                       FastAPI Server                          │
├──────────────────────────────────────────────────────────────┤
│  POST /api/v1/patent/generate                                │
│  POST /api/v1/patent/generate/stream (SSE)                   │
│                         │                                    │
│                         ▼                                    │
│  ┌──────────────────────────────────────────────────────┐    │
│  │            PatentPipeline (LangGraph)                  │    │
│  │                                                       │    │
│  │  classify_triz → search_internal → evaluate_context   │    │
│  │                       ▲                    │          │    │
│  │                       │         sufficient / insufficient │
│  │                       │           │           │        │    │
│  │                       │     generate_idea  search_kipris │  │
│  │                       │           │           │        │    │
│  │                       │           ◄───────────┘        │    │
│  │                       │           │                    │    │
│  │                       │     evaluate_novelty           │    │
│  │                       │           │                    │    │
│  │                       │     novel / not_novel          │    │
│  │                       │       │         │              │    │
│  │                       │  draft_patent   evade          │    │
│  │                       └─────────────────┘              │    │
│  └──────────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────────┘
         │                    │                    │
         ▼                    ▼                    ▼
   ┌──────────┐        ┌───────────┐        ┌──────────┐
   │ ChromaDB │        │ KIPRISplus│        │  Gemini  │
   │(Vector DB)│       │  Open API │        │3.0 Flash │
   └──────────┘        └───────────┘        └──────────┘
```

## 8-Node Pipeline

| Node | Purpose | Tech |
| :-- | :-- | :-- |
| `classify_triz` | LLM judges top-3 TRIZ principles from problem description | Gemini 3.0 Flash |
| `search_internal` | Hybrid search ChromaDB (BM25 + dense + CrossEncoder rerank) | CrossEncoder |
| `evaluate_context` | CRAG: LLM judges if retrieved context is sufficient | Gemini 3.0 Flash |
| `search_kipris` | Fallback: KIPRISplus API call when internal context insufficient | httpx |
| `generate_idea` | Generate invention idea using TRIZ principles + prior art | Gemini 3.0 Flash |
| `evaluate_novelty` | Evaluate patentability/novelty vs prior art | Gemini 3.0 Flash |
| `evade` | Redesign idea to differentiate from prior art (loop back) | Gemini 3.0 Flash |
| `draft_patent` | Structured output → PatentDraft (KIPO format) + DOCX | Gemini 3.0 Flash |

## 3 Conditional Edges

1. **After `evaluate_context`:** If context is sufficient → `generate_idea`. If insufficient → `search_kipris` → `generate_idea`.
2. **After `evaluate_novelty`:** If novel (score below threshold) → `draft_patent`. If not novel → `evade` (loop back to `evaluate_novelty`).
3. **After `evade`:** If max attempts reached → `draft_patent` (proceed with best attempt). Otherwise → loop.

## CRAG Pattern (Corrective RAG)

The `evaluate_context` node implements the **CRAG** (Corrective RAG) pattern:

1. After internal ChromaDB search, an LLM evaluates whether the retrieved documents are sufficient to answer the query
2. If **sufficient** — proceed directly to idea generation using internal context
3. If **insufficient** — fall back to the external KIPRISplus API for additional prior art, then proceed

This ensures the pipeline gracefully handles gaps in the local patent corpus.

## Key State Model

**AgentState** (`app/models/state.py`) — LangGraph TypedDict tracking:
- `problem_description`, `technical_field` — user input
- `triz_principles` — classified TRIZ principles
- `similar_patents` — retrieved prior art
- `context_sufficient` — CRAG evaluation result
- `novelty_score` — current novelty assessment
- `current_step` — for SSE streaming progress updates
- `evasion_count` — tracks evasion loop iterations

## Hybrid Search (search_internal)

Three-layer retrieval strategy:

1. **BM25 (Sparse):** Keyword-based retrieval using `rank-bm25`. Catches exact terminology matches (e.g., "열방출 구조체").
2. **Vector Search (Dense):** Semantic similarity via ChromaDB with `text-embedding-3-small` embeddings. Catches conceptually similar patents.
3. **Cross-Encoder Reranking:** `sentence-transformers` Cross-Encoder rescores the merged candidate list for calibrated similarity scores.

**Parameters:**
- `RETRIEVAL_TOP_K=20` — candidates from each retriever
- `RERANK_TOP_K=5` — final results after reranking

## Data Flow

```text
User Input (problem_description, technical_field)
  │
  ▼
classify_triz()
  → top-3 TRIZ principles with matching_score
  │
  ▼
search_internal()
  → similar patents from ChromaDB (BM25 + vector + rerank)
  │
  ▼
evaluate_context()
  → context_sufficient: true/false (CRAG)
  │
  ├─ sufficient ──→ generate_idea()
  │                   │
  └─ insufficient ─→ search_kipris() → generate_idea()
                                          │
                                          ▼
                                    evaluate_novelty()
                                          │
                                    ├─ novel ──→ draft_patent() → PatentDraft + DOCX
                                    │
                                    └─ not novel ─→ evade() → (loop back)
```

## Key Files

| File | Purpose |
| :-- | :-- |
| `app/services/reasoning_agent.py` | PatentPipeline — LangGraph graph definition, all 8 nodes |
| `app/services/patent_service.py` | Thin wrapper over PatentPipeline |
| `app/services/patent_searcher.py` | Hybrid search (BM25 + ChromaDB + CrossEncoder) |
| `app/services/triz_classifier.py` | TRIZ classification (standalone async function) |
| `app/services/draft_generator.py` | Structured output + DOCX generation |
| `app/models/state.py` | AgentState TypedDict |
| `app/models/patent_draft.py` | PatentDraft + SimilarPatent models |
| `app/models/triz.py` | TRIZPrinciple model |
| `app/prompts/` | Centralized LLM prompts (classifier, evasion, triz_expert, novelty, crag) |

## External Dependencies

| Service | Purpose | Auth |
| :-- | :-- | :-- |
| Google Gemini API | LLM generation (all pipeline nodes) | `GOOGLE_API_KEY` |
| OpenAI API | Embeddings only (`text-embedding-3-small`) | `OPENAI_API_KEY` |
| KIPRISplus API | Korean patent data (fallback search) | `KIPRIS_API_KEY` |
| ChromaDB | Local vector storage | No auth (local) |
