# ConceptLens

**AI-assisted generation of structured visual explainers from study material.**

ConceptLens is a web application that turns pasted text or text-bearing PDFs into a persistent, chapter-wise learning explainer. Each explainer has definitions, narration, key points, worked examples, per-chapter SVG diagrams, prerequisites, revision flags and explained multiple-choice questions.

**Live demo:** https://snap-fidelity-lab.lovable.app

> B.Tech (Information Technology) capstone project, Engineering College Ajmer (Bikaner Technical University), Academic Session 2026-27.

---

## Why ConceptLens?

Flat summaries don't show which topics must be understood first, how a mechanism unfolds, or whether you actually understood it. ConceptLens generates a saved, navigable study object instead:

- **Ordered chapters** (8-12) covering the whole document
- **Per-chapter SVG diagrams** and a chapter map
- **Knowledge DNA panel**: prerequisites and revision flags
- **Practice and chapter quizzes** with explanations and four score bands (Excellent / Good / Needs review / Weak)

The design is motivated by test-enhanced learning (Roediger & Karpicke, 2006) and multimedia learning (Mayer, 2009). The project does not run a learning-outcome study.

## Features

| Area | What it does |
|---|---|
| Authentication | Email/password and Google sign-in; per-user data isolation |
| Ingestion | Pasted text, TXT/Markdown, and text-bearing PDFs |
| PDF handling | Text extracted **in the browser** with PDF.js; the original PDF is never stored |
| Persistence | Page-aware chunks (~40,000 chars) in PostgreSQL with row-level security |
| Generation | Map-reduce summarisation for long sources, then one schema-constrained Gemini call, validated with Zod |
| Learning UI | Chapter player, chapter map (4 layouts), SVG diagrams, Knowledge DNA |
| Assessment | Inline practice set and chapter quiz, scored locally |

## Architecture

```
React browser (TanStack Router + Query, SVG UI, quiz state)
   │  PDF.js worker: local text extraction (no binary upload)
   │
   ├── RPC ──► TanStack Start server functions
   │             • Bearer-token + CSRF middleware
   │             • Document / chunk writes
   │             • AI orchestration + Zod validation
   │                 │                    │
   │                 ▼                    ▼
   │          Managed PostgreSQL     Lovable AI Gateway
   │          (RLS, JSONB)           (Google Gemini)
   │
   └── SDK reads of saved rows (RLS-protected)

Managed Auth: password + Google OAuth, JWT claims
```

**Generation pipeline**

1. Server reads all chunks in order and groups them into batches of 50,000 characters.
2. One batch is sent directly to the final call. Multiple batches get a *map* step (study notes per batch) and, if needed, one *reduce* step.
3. A single structured call (`Output.object(schema)`, up to 32,000 output tokens) returns the explainer.
4. If no valid object is returned, a raw-JSON fallback is parsed and validated with the same schema.
5. The validated result is saved before the user is navigated to it.

Number of model calls: `1` if `B = 1`, otherwise `B + R + 1`, where `B = ceil(N / 50,000)` and `R` is the number of reduce calls.

## Tech stack

| Technology | Role |
|---|---|
| React 19 + TypeScript 5.9 | UI and typed contracts |
| TanStack Start / Router / Query | Full-stack framework, routing, server functions, remote state |
| Vite 8, Tailwind CSS 4 | Build tooling and styling |
| Supabase (Auth + PostgreSQL) via Lovable Cloud | Authentication, storage, row-level security |
| Vercel AI SDK (`ai`) + OpenAI-compatible adapter | Structured generation through the gateway (wire protocol only; no OpenAI model is used) |
| Zod | Runtime schema validation |
| pdfjs-dist (PDF.js) | Browser-side PDF text extraction |
| Radix UI, Lucide, Sonner | Accessible components, icons, toasts |
| Remotion (separate sample) | Offline video sample, not connected to the app |

Configured model: `google/gemini-3.6-flash` (via Lovable AI Gateway).

## Database

Four public tables, all with RLS enabled and an `authenticated` ownership policy (`auth.uid() = id` or `user_id`):

- `profiles`: created by a trigger on sign-up
- `documents`: metadata, status, 4,000-char preview for PDFs
- `document_chunks`: full extracted text, unique on `(document_id, chunk_index)`
- `explainers`: generated chapters, concepts, relations, prerequisites, revision flags and questions (JSONB)

No storage buckets exist, since the PDF binary is not stored. Migrations are in `supabase/migrations/`.

## Getting started

### Prerequisites

- Node.js 22+ (npm or Bun)
- A Supabase-compatible backend (Lovable Cloud project) and an AI gateway key

### Install and run

```bash
git clone https://github.com/Kshitiz-C9/snap-fidelity-lab.git
cd snap-fidelity-lab
npm install
npm run dev
```

Other scripts: `build`, `build:dev`, `preview`, `lint`, `format`.

> Both `bun.lock` and `package-lock.json` exist and disagree in places. Pick one package manager and stay with it.

### Environment variables

Create a `.env` file. Names only; never commit real values.

| Variable | Scope | Purpose |
|---|---|---|
| `VITE_SUPABASE_URL` | Browser / public | Backend connection |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | Browser / public | Public SDK project key |
| `VITE_SUPABASE_PROJECT_ID` | Browser / public | Integration identity |
| `SUPABASE_URL` | Server | Per-request backend client |
| `SUPABASE_PUBLISHABLE_KEY` | Server | User-scoped server client |
| `SUPABASE_PROJECT_ID` | Integration metadata | Project reference |
| `LOVABLE_API_KEY` | Server / private | AI gateway authorisation |
| `SUPABASE_SERVICE_ROLE_KEY` | Privileged server | Admin-client capability; unused in the core pipeline |
| `PUPPETEER_EXECUTABLE_PATH` | Offline video tooling | Optional browser path |

Variables prefixed `VITE_` are bundled into the browser and must never hold secrets.

## Project structure

```
src/
├── routes/                  # /, /auth, /upload, /library, /explainer/$id, /quiz/$id
├── components/              # AppShell, RequireAuth, explainer/ (StepPlayer, StepStage, TopicVisual, ...)
├── hooks/useAuth.tsx
├── integrations/            # Generated Supabase + Lovable auth clients and middleware
└── lib/
    ├── conceptlens.functions.ts   # Writes, chunk reads, map-reduce, Q&A
    ├── conceptlens-prompts.ts
    ├── explainer-schema.ts
    └── ai-gateway.server.ts
supabase/migrations/         # SQL migrations
remotion/                    # Standalone video sample (not integrated)
```

Generated files (route tree, integration clients) should not be edited by hand.

## Limits

| Item | Limit |
|---|---|
| Pasted text | 200 to 120,000 chars in the UI (server max 200,000) |
| TXT / Markdown | Sliced to 120,000 chars |
| PDF | No fixed size or page ceiling; needs at least 200 non-whitespace characters |
| Notes | 20,000 chars (excess silently omitted) |
| Chunk target | ~40,000 chars (server max 200,000) |
| AI batch / reduce slice | 50,000 chars |

## Known limitations

These come from the read-only audit of the source and live schema (1 November 2026):

- **No OCR**: scanned PDFs are rejected with guidance; mixed scanned/text PDFs can pass the check.
- **Lossy long-document handling**: map-reduce summarisation has no coverage verification.
- **Counts not enforced**: chapter and question counts are requested in the prompt but not enforced by the schema.
- **Chunk ownership gap**: a chunk's `user_id` is not tied to its parent document's owner, and the append function doesn't check the parent first. This gives no read access to others' data but allows inconsistent ownership.
- **Unbounded browser memory** during PDF extraction; partial drafts can remain after upload failures.
- **No rate limiter or quota**, no resumable jobs, no retry/backoff for AI errors.
- **Scores are not saved**, and correct answers are delivered to the browser (formative self-assessment, not an exam system).
- **Not verified**: hosted email, Google OAuth callbacks, encryption settings, and AI gateway data retention.
- AI-generated content can be wrong; verify important facts against your source.

## Roadmap

Proposed, not committed: parent/chunk ownership enforcement and strict validation; private file storage and resumable uploads; opt-in OCR; token-aware chunking with citations and coverage audit; domain-specific simulations; text-to-speech and video export; saved quiz attempts and retrieval-backed chat; behaviour tests and monitoring.

## Team

| Name | Roll No. |
|---|---|
| Utkarsh Gupta | 23EEAIT053 |
| Kshitiz Jain | 23EEAIT033 |
| Shashikant Sharma | 23EEAIT050 |
| Rajveer Meghwanshi | 23EEAIT047 |

**Supervisor:** Mr. Ravinder Singh, Assistant Professor, Department of Computer Science & Engineering, Engineering College Ajmer.

## References

Key sources: Vaswani et al. (2017) *Attention Is All You Need*; Lewis et al. (2020) RAG; Dean & Ghemawat (2008) MapReduce; Roediger & Karpicke (2006); Mayer (2009). The full list is in the project report.

## License

No license has been chosen yet. Add a `LICENSE` file (for example MIT) before others reuse this code.
