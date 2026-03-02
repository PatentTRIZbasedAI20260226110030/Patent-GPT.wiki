# Patent-GPT Wiki

Welcome to the Patent-GPT project wiki.

## Project Overview

**Patent-GPT** is an agentic RAG-based invention copilot that combines TRIZ methodology with Large Language Models. It helps users go from a vague problem or keyword to a structured, novel patent draft.

**Core Flow:** Problem Input → TRIZ-based Idea Generation → Prior Art Search → Novelty Evaluation → Evasion Design (if needed) → Structured Patent Draft (KIPO format)

## Target Users

- **Individual Inventors** — Have a problem but lack a systematic way to turn it into a patentable idea
- **Aspiring Entrepreneurs** — Want to build a patent portfolio for business
- **R&D Engineers** — Need to quickly explore inventive design alternatives

## Quick Links

| Page | Description |
| :-- | :-- |
| [Architecture](Architecture) | All-in-LangGraph pipeline: 8 nodes, 3 conditional edges, CRAG pattern |
| [TRIZ Methodology](TRIZ-Methodology) | The 40 inventive principles and few-shot persona logic |
| [API Reference](API-Reference) | REST endpoints, request/response schemas, SSE streaming |
| [Frontend Guide](Frontend-Guide) | Next.js 16 App Router, 9-screen flow, component library |
| [Development Setup](Development-Setup) | Environment setup, prerequisites, running locally |

## Tech Stack

| Category | Technology |
| :-- | :-- |
| Language | Python 3.11+, TypeScript 5 |
| Backend | FastAPI, Uvicorn |
| Frontend | Next.js 16, React 18, Tailwind CSS, Shadcn UI |
| LLM Orchestration | LangChain, LangGraph |
| LLM | Gemini 3.0 Flash (via `langchain-google-genai`) |
| Embeddings | OpenAI text-embedding-3-small |
| Vector DB | ChromaDB (local, in-process) |
| Patent Data | KIPRISplus Open API |
| Search | BM25 + Cross-Encoder reranking |
| Output | Pydantic Structured Output + python-docx |
| Design | Figma ([9-screen wireframe](https://www.figma.com/design/Fj1QMqY2ANhUoWriXxsiDA/Patent-GPT?node-id=2-688)) |

## Milestones

| Version | Scope | Status |
| :-- | :-- | :--: |
| v0.1.0 | Foundation — scaffolding, config, models, API skeleton | Done |
| v0.2.0 | Core Services — TRIZ classifier, KIPRISplus, hybrid search | Done |
| v0.3.0 | Agent & Output — LangGraph reasoning, draft generator | Done |
| v0.4.0 | Ship — route wiring, full tests, polish | Done |
| v0.5.0 | UI/UX — Figma 9-screen wireframe, Next.js frontend scaffold | Done |
| v0.6.0 | Integration — SSE streaming, frontend-backend alignment, E2E | In Progress |
| v0.7.0 | Intelligence — RAGAS evaluation, TRIZ Contradiction Matrix, memory | Planned |

## Repository

- **GitHub:** [Patent-GPT](https://github.com/PatentTRIZbasedAI20260226110030/Patent-GPT)
- **Main branch:** `develop`
- **GitHub Pages:** [patenttrizbasedai20260226110030.github.io/Patent-GPT](https://patenttrizbasedai20260226110030.github.io/Patent-GPT/)

## Team

**Team 5** · Track C (New AI Service Planning) · AI Bootcamp 2026
Presentation: 2026-03-04
