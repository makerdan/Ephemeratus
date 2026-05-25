# Ephemeratus

A museum-grade digital archive for ephemera collectors.

Ephemeratus is a full-stack web application for cataloging, organizing, and researching physical ephemera—primarily vintage postcards and trade cards, with support for stamps and other collectibles. It combines precise manual cataloging with AI-powered analysis to extract metadata, transcribe handwritten text, estimate dates, and surface historical context automatically.

> **Status:** Closed beta

---

## Features

### Collection Management

- **Items** — the core unit of the archive. Each item stores front and back images, condition rating, type (postcard / trade card), publisher, decade of origin, country, descriptive tags, depicted entities (people, places, subjects), and a full handwritten message transcription.
- **Albums** — user-created groupings that hold any number of items, functioning as logical sub-collections or themes.
- **Personal Sets** — many-to-many groupings distinct from albums; one item can belong to multiple sets simultaneously.
- **Official Sets** — curated, museum-quality checklists of known historical series (e.g., Allen & Ginter N162, Detroit Publishing, Liebig trade cards, early US/UK/Canadian stamp issues, World’s Fair postcard runs). Users track slot-by-slot completion with a coin-book–style grid view, progress bar, and a completion celebration. Completing a set unlocks a full historical essay about the series.

### Ingestion & Capture

- **Upload** — drag-and-drop or file-picker upload of front and (optionally) back scan images.
- **Capture** — a mobile-optimized camera interface for photographing items in the field, with manual and AI-assisted cropping steps and a multi-shot, high-quality scan mode.
- **Batch review** — multiple uploaded items can be reviewed, approved, or discarded in a single grid workflow before being committed to the collection.

### AI Analysis

All analysis is powered by **Claude Sonnet 4** (vision) via the Anthropic API.

- **Automatic metadata extraction** — item type detection, publisher identification, decade estimation, country of origin, condition suggestion.
- **Tag generation** — AI-proposed descriptive tags matched against a controlled vocabulary and materialized with ancestor tags.
- **Entity extraction** — depicted people, places, and subjects extracted as structured entities with relationships.
- **Handwriting transcription** — full OCR of handwritten messages on the back of items, including postmarks and address blocks.
- **Historical context** — a generated narrative paragraph placing the item in its historical and cultural context.
- **Selective re-analysis** — individual analysis sections (transcription, context, tags, entities) can be re-run independently without triggering a full re-analysis.
- **AI quality dashboard (admin)** — golden-set regression harness for reviewing prompt and model changes against a fixed fixture library.

### AI Colorization

Black-and-white or sepia items can be colorized using AI image generation (via the Poe API / Replicate). The workflow supports:

- An optional natural-language prompt to guide the colorization style
- Optional upscaling before colorization for better detail resolution
- An optional refinement pass with additional instructions
- Side-by-side before/after comparison before saving or discarding the result

### Multimodal Search

A unified search experience at `/search` combines four retrieval strategies, merged and ranked by weighted score:

| Signal | Weight | Description |
|---|---:|---|
| Tag | 1.0 | Exact slug and alias match in the tag vocabulary |
| Entity | 1.0 | Exact match on depicted entity names |
| Full-text | 0.4 | Postgres `tsvector` search across item messages and metadata |
| Semantic (vector) | 0.6 | OpenAI `text-embedding-3-small` cosine similarity |

Results carry provenance badges (**Tag / Entity / FTS / Semantic / Visual**) so users can see why an item matched.

- **Visual Search** — an image can be dropped into the search zone or provided as a URL. Claude Vision extracts a descriptive caption and keywords from the image, which are then run through the same hybrid pipeline. Results are flagged with a green “Visual” badge.
- Search input is debounced; a query classifier pre-processes queries to extract structured concept terms before the pipeline runs.

### Collection Browsing

The main `/collection` view supports:

- **Grid** — image-first card layout with infinite scroll
- **List** — sortable tabular view
- **Timeline** — chronological view grouped by decade
- **Filter sidebar** — filter by condition, type, decade, country, album, set, tag, and free-text search
- **Saved Views** — any combination of active filters can be named and saved, then recalled from a toolbar popover. Saved views are user-scoped and stored server-side.

### Dashboard & Statistics

An analytics dashboard at `/dashboard` shows:

- **Summary counters** — total items, albums, sets in progress, and countries represented, with animated number transitions
- **Recent activity** — the last items added to the collection
- **Surprise me** — a randomly selected item from the collection as a discovery prompt
- **Four charts (Recharts)** — breakdown by condition, decade of origin, item type, and country, each filterable by:
- Last 30 days
- This year
- All time
- Custom date range (month/year start + end picker)
- **Quirky stats** — fun facts generated from collection data (rarest condition, most-represented decade, etc.)
- **Set completion progress** — a progress bar per official set currently being tracked
- **Achievements** — milestone badges unlocked as the collection grows

### Research Module

A dedicated research workspace for supporting materials:

- **Notes** — freeform research notes linked to items or standalone
- **Documents** — fully OCR’d documents with embedded search; ingested via a background worker pipeline
- **Saved Pages** — web page bookmarks with scraped content and vector embeddings for semantic search
- **Images** — standalone research image references
- **Knowledge Articles** — a wiki-style repository of user-authored historical articles, searchable by content embedding
- **Research Wishlist** — a queue of items to acquire or research further

### AI Assistant

A global in-app chat assistant available on any page, powered by the user’s choice of model:

| Model | Provider |
|---|---|
| Claude Sonnet 4 | Anthropic — best for historical analysis |
| GPT-4o | OpenAI — versatile and fast |
| Gemini 2.0 Flash | Google — great for research |
| Llama 3.1 405B | Meta — open-source |

The assistant has access to the user’s collection context and knowledge base and can answer questions about specific items or the collection as a whole.

### Item Detail View

Each item’s detail page provides:

- Front/back flip-card with 3D animation
- Zoomable high-resolution image lightbox
- All AI-extracted metadata displayed inline with one-click editing
- Tag management — add, remove, and browse suggested tags
- Entity list with relationship descriptions
- Full back transcription with postmark and address parsing
- Album assignment — add to existing albums or create a new one inline
- Official set slot assignment — assign the item to a specific position in an official checklist
- AI re-analysis controls per section
- Colorization launch and comparison
- Per-item AI assistant chat
- Print view

### Admin Tools

Gated to users with the admin role:

- **Tag Candidates** — AI-proposed tags that didn’t match the controlled vocabulary are queued here for review. Admins can promote a candidate to the vocabulary with a chosen category or delete it.
- **Set Proposals** — community-contributed definitions for new official sets, reviewed before publication.
- **AI Quality** — manual regression suite against golden fixture items for evaluating prompt changes.
- **Embedding Stats** — coverage metrics for the vector embedding pipeline.

---

## Tech Stack

### Frontend (`artifacts/ephemeratus`)

- React 19 + Vite
- TypeScript
- Wouter — lightweight client-side routing
- TanStack Query — server state and caching (hooks auto-generated from OpenAPI)
- shadcn/ui + Tailwind CSS — component library and styling
- Recharts — dashboard charts
- Framer Motion — animations

### Backend (`artifacts/api-server`)

- Node.js + Express
- TypeScript
- Drizzle ORM + PostgreSQL
- Zod — request/response validation (schemas auto-generated from OpenAPI)
- Clerk — authentication and user management
- UploadThing — image storage
- Pino — structured logging

### AI & External Services

- Anthropic Claude Sonnet 4 — vision analysis (metadata, transcription, context)
- OpenAI `text-embedding-3-small` — semantic search embeddings
- Poe API — image colorization and upscaling (Replicate-backed)

### Shared Libraries

- `lib/db` — Drizzle schema and database connection
- `lib/api-zod` — auto-generated Zod schemas from the OpenAPI spec
- `lib/api-client-react` — auto-generated TanStack Query hooks

### Tooling

- pnpm workspaces — monorepo management
- Orval — OpenAPI → Zod + React Query codegen
- Vitest — unit and integration tests
- ESLint + Prettier — linting and formatting
- Husky + lint-staged — pre-commit hooks

---

## Project Structure

```text
ephemeratus/
├── artifacts/
│ ├── ephemeratus/ # React + Vite frontend
│ └── api-server/ # Express + Drizzle API
├── lib/
│ ├── db/ # Shared Drizzle schema + migrations
│ ├── api-zod/ # Generated Zod schemas
│ └── api-client-react/ # Generated React Query hooks
├── scripts/ # Seed and backfill utilities
├── tests/
│ ├── unit/
│ ├── integration/
│ └── components/
├── pnpm-workspace.yaml
└── vitest.config.ts
```

---

## Getting Started

### Prerequisites

- Node.js 20+
- pnpm 9+
- PostgreSQL database

### Environment Variables

| Variable | Required | Description |
|---|---|---|
| `DATABASE_URL` | Yes | PostgreSQL connection string |
| `CLERK_SECRET_KEY` | Yes | Clerk backend secret |
| `VITE_CLERK_PUBLISHABLE_KEY` | Yes | Clerk frontend publishable key |
| `ANTHROPIC_API_KEY` | Yes | Claude Vision analysis |
| `OPENAI_API_KEY` | Optional | Text embeddings (search degrades gracefully without it) |
| `POE_API_KEY` | Optional | AI colorization and AI assistant |
| `UPLOADTHING_SECRET` | Yes | Image storage |
| `SESSION_SECRET` | Yes | Session signing |
| `WORKER_SECRET` | Optional | Internal background worker authentication |
| `ALLOWED_EMAILS` | Optional | Comma-separated closed-beta allowlist (empty = open) |

### Installation

```bash
pnpm install
```

### Database Setup

```bash
# Apply schema migrations
psql "$DATABASE_URL" -f lib/db/migrations/0000_initial.sql
psql "$DATABASE_URL" -f lib/db/migrations/0001_rename_tables.sql

# Optional: seed official sets reference data
pnpm --filter @workspace/scripts run seed:official-sets
pnpm --filter @workspace/scripts run seed:stamps
pnpm --filter @workspace/scripts run seed:postcards
```

### Development

The project runs as two concurrent services:

```bash
# API server (Express, port from $PORT)
pnpm --filter @workspace/api-server run dev

# Frontend (Vite)
pnpm --filter @workspace/ephemeratus run dev
```

### Codegen

After modifying the OpenAPI spec, regenerate the Zod schemas and React Query hooks:

```bash
pnpm run codegen
```

### Testing

```bash
pnpm test # watch mode
pnpm test:run # single CI run
pnpm test:coverage # v8 coverage report
pnpm run validate # typecheck + lint + format + tests
```

For the AI vision regression suite (requires `POE_API_KEY` and makes real API calls):

```bash
pnpm test:ai
```

### Admin Access

After signing in at least once, promote an account to admin:

```sql
UPDATE users SET role = 'admin' WHERE email = 'you@example.com';
```

---

## API Overview

All endpoints are under `/api` and require Clerk authentication unless noted.

| Resource | Endpoints |
|---|---|
| Items | `GET/POST /api/items`, `GET/PATCH/DELETE /api/items/:id` |
| Analysis | `POST /api/items/:id/analyze` |
| Colorization | `POST /api/items/:id/colorize`, `POST /api/items/:id/colorize/save` |
| Albums | `GET/POST /api/albums`, `GET/PATCH/DELETE /api/albums/:id` |
| Personal Sets | `GET/POST /api/sets`, `GET/PATCH/DELETE /api/sets/:id`, `GET /api/sets/:id/items` |
| Item↔Set | `PUT/DELETE /api/items/:id/sets/:setId` |
| Official Sets | `GET /api/official-sets`, `GET /api/official-sets/:id/coin-book`, `POST/DELETE /api/official-sets/:id/collect`, `POST/DELETE /api/official-sets/:id/positions/:positionId/assign` |
| Saved Views | `GET/POST /api/collection-views`, `PATCH/DELETE /api/collection-views/:id` |
| Search | `GET /api/search?q=...`, `POST /api/search/visual` |
| Stats | `GET /api/stats/by-condition`, `GET /api/stats/by-decade`, `GET /api/stats/by-type`, `GET /api/stats/by-country` (all accept `?from=&to=` ISO date params) |
| Knowledge | `GET/POST /api/knowledge/articles`, `GET/POST /api/research/notes`, `/documents`, `/pages`, `/images` |
| Assistant | `GET /api/assistant/models`, `POST /api/assistant/chat` |
| Tag Candidates | `GET /api/tag-candidates`, `POST /api/tag-candidates/:id/promote`, `DELETE /api/tag-candidates/:id` |
| Health | `GET /api/health` |

---

## License

MIT

