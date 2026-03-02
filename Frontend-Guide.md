# Frontend Guide

## Tech Stack

| Technology | Version | Purpose |
| :-- | :-- | :-- |
| Next.js | 16 | React framework (App Router) |
| React | 18 | UI library |
| TypeScript | 5 | Type safety |
| Tailwind CSS | 3 | Utility-first CSS |
| Shadcn UI | — | Component library (based on Radix UI) |

## 9-Screen Flow

```
S-01 Landing → S-02 Problem Input → S-03 Analysis Loading → S-04 TRIZ Results
→ S-05 Similar Patents → S-06 Evasion Design → S-07 Patent Draft → S-08 Download
                                                                        |
S-09 Quick Search (standalone prior art search)
```

## Screen Routes

| Screen | Route | Component | API |
| :-- | :-- | :-- | :-- |
| S-01 Landing | `/` | `app/page.tsx` | — |
| S-02 Problem Input | `/generate` | `PatentForm.tsx` | — |
| S-03 Analysis Loading | `/generate` (state) | `LoadingSteps.tsx` | `POST /generate/stream` |
| S-04 TRIZ Results | `/generate` (state) | `TrizCard.tsx`, `ResultPanel.tsx` | (from response) |
| S-05 Similar Patents | `/generate` (state) | `PatentCard.tsx` | (from response) |
| S-06 Evasion Design | `/generate` (state) | `ResultPanel.tsx` | (from response) |
| S-07 Patent Draft | `/generate` (state) | `ResultPanel.tsx` | (from response) |
| S-08 Download | `/generate` (state) | `DownloadButton.tsx` | `GET /patent/{draft_id}/docx` |
| S-09 Quick Search | `/search` | `search/page.tsx` | `POST /search` |

## Key Files

| File | Purpose |
| :-- | :-- |
| `frontend/src/types/patent.ts` | TypeScript interfaces synced with backend Pydantic schemas |
| `frontend/src/lib/api.ts` | API client (`generatePatent`, `generatePatentStream`, `searchPatent`, `downloadDocx`, `healthCheck`) |
| `frontend/src/app/page.tsx` | S-01 Landing page |
| `frontend/src/app/generate/page.tsx` | S-02 through S-08 (stateful generate flow) |
| `frontend/src/app/search/page.tsx` | S-09 Quick search |
| `frontend/src/components/PatentForm.tsx` | Problem input form component |
| `frontend/src/components/LoadingSteps.tsx` | 4-stage pipeline progress indicator |
| `frontend/src/components/ResultPanel.tsx` | Generation result display (TRIZ, patents, draft) |
| `frontend/src/components/TrizCard.tsx` | TRIZ principle card with matching score |
| `frontend/src/components/PatentCard.tsx` | Similar patent card with similarity score |
| `frontend/src/components/DownloadButton.tsx` | DOCX download trigger |
| `frontend/src/components/ui/` | Shadcn UI primitives |

## API Client

The API client in `frontend/src/lib/api.ts` provides typed functions:

```typescript
// Full pipeline (blocking)
generatePatent(request: PatentGenerateRequest): Promise<PatentGenerateResponse>

// Full pipeline (SSE streaming)
generatePatentStream(request: PatentGenerateRequest, onStep: callback): Promise<void>

// Standalone prior art search
searchPatent(request: PatentSearchRequest): Promise<PatentSearchResponse>

// Download generated DOCX
downloadDocx(draftId: string): Promise<Blob>

// Backend health check
healthCheck(): Promise<HealthResponse>
```

## Design References

- **Figma Wireframe:** [Patent-GPT (9 screens)](https://www.figma.com/design/Fj1QMqY2ANhUoWriXxsiDA/Patent-GPT?node-id=2-688)
- **Interactive Prototype:** [CodeSandbox](https://codesandbox.io/p/sandbox/mlc68g)
- **Static HTML Wireframe:** `.cursor/한승환 작업 - (03.01)/patent-gpt-light.html`
- **Screen Definition Doc:** `frontend/docs/SCREEN_DEFINITION.md`
- **Figma Design Guide:** `frontend/docs/FIGMA_GUIDE.md`

## Running the Frontend

```bash
cd frontend
npm install
npm run dev
# Open http://localhost:3000
```

Requires `frontend/.env.local` with:

```env
NEXT_PUBLIC_API_URL=http://localhost:8000
```

## Build & Lint

```bash
npm run build    # Production build
npm run lint     # ESLint (next lint)
```
