# Ephemeratus

> A museum-grade digital archive for ephemera collectors.

Ephemeratus is a full-stack web application for cataloging, organizing, and researching physical ephemera — primarily vintage postcards and trade cards, with support for stamps and other collectibles. It combines precise manual cataloging with AI-powered analysis to extract metadata, transcribe handwritten text, estimate dates, and surface historical context automatically.

Currently in **closed beta**.

---

## Table of Contents

- [Features](#features)
  - [Collection Management](#collection-management)
  - [Ingestion & Capture](#ingestion--capture)
  - [AI Analysis](#ai-analysis)
  - [AI Colorization](#ai-colorization)
  - [Multimodal Search](#multimodal-search)
  - [Collection Browsing](#collection-browsing)
  - [Dashboard & Statistics](#dashboard--statistics)
  - [Research Module](#research-module)
  - [AI Assistant](#ai-assistant)
  - [Item Detail View](#item-detail-view)
  - [Admin Tools](#admin-tools)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [API Overview](#api-overview)
- [Testing](#testing)
- [Closed Beta](#closed-beta)
- [License](#license)

---

## Features

### Collection Management

- **Items** — the core unit of the archive. Each item stores front and back images, condition rating, type (postcard / trade card), publisher, decade of origin, country, descriptive tags, depicted entities (people, places, subjects), and a full handwritten message transcription.
- **Albums** — user-created groupings that hold any number of items, functioning as logical sub-collections or themes. An item belongs to at most one album.
- **Personal Sets** — many-to-many groupings distinct from albums; one item can belong to multiple sets simultaneously. Managed at `/my-sets`.
- **Official Sets** — curated, museum-quality checklists of known historical series (e.g. Allen & Ginter N162, Detroit Publishing, Liebig trade cards, early US/UK/Canadian stamp issues, World's Fair postcard runs). Users track slot-by-slot completion with a coin-book–style grid view, progress bar, and a completion celebration. Completing a set unlocks a full historical essay about the series.

### Ingestion & Capture

- **Upload** — drag-and-drop or file-picker upload of front and (optionally) back scan images.
- **Capture** — a mobile-optimized camera interface for photographing items in the field, with manual and AI-assisted cropping steps and a multi-shot high-quality scan mode with haptic feedback.
- **Batch review** — multiple uploaded items can be reviewed, approved, or discarded in a single grid workflow before being committed to the collection.

### AI Analysis

All analysis is powered by **Claude claude-sonnet-4** (vision) via the Anthropic API.

- **Automatic metadata extraction** — item type detection, publisher identification, decade estimation, country of origin, condition suggestion.
- **Tag generation** — AI-proposed descriptive tags matched against a controlled vocabulary with ancestor tag materialisation.
- **Entity extraction** — depicted people, places, and subjects extracted as structured entities with relationships.
- **Handwriting transcription** — full OCR of handwritten messages on the back of items, including postmarks and address blocks.
- **Historical context** — a generated narrative paragraph placing the item in its historical and cultural context.
- **Selective re-analysis** — individual analysis sections (transcription, context, tags, entities) can be re-run independently without triggering a full re-analysis.
- **Ingestion pipeline** — after every successful AI analysis, a background worker resolves tags against the controlled vocabulary, materialises ancestor tags, inserts depicted entities and relationships, upserts item messages, and enqueues text embeddings for vector search.

### AI Colorization

Black-and-white or sepia items can be colorized using AI image generation (Poe API / Replicate). The workflow supports:

- An optional natural-language prompt to guide the colorization style.
- Optional upscaling before colorization for better detail resolution.
- An optional refinement pass with additional text instructions.
- Side-by-side before/after comparison before saving or discarding the result.

### Multimodal Search

A unified search experience at `/search` combining four retrieval strategies, merged and ranked by weighted score:

| Signal | Weight | Description |
|---|---|---|
| Tag | 1.0 | Exact slug and alias match in the tag vocabulary |
| Entity | 1.0 | Exact match on depicted entity names |
| Full-text | 0.4 | Postgres `tsvector` search across item messages and metadata |
| Semantic (vector) | 0.6 | OpenAI `text-embedding-3-small` cosine similarity |

Results carry **provenance badges** (Tag / Entity / FTS / Semantic / Visual) so users can see exactly why an item matched. Input is debounced; a query classifier pre-processes queries to extract structured concept terms before the pipeline runs.

**Visual Search** — an image can be dropped into the search zone or supplied as a URL. Claude vision extracts a descriptive caption and keywords from the image, which are then run through the same hybrid pipeline. Results are flagged with a green "Visual" badge.

### Collection Browsing

The main `/collection` view supports:

- **Grid** — image-first card layout with infinite scroll.
- **List** — sortable tabular view.
- **Timeline** — chronological view grouped by decade.
- **Filter sidebar** — filter by condition, type, decade, country, album, set, tag, and free-text search.
- **Saved Views** — any combination of active filters can be named and saved server-side, then recalled from a toolbar popover (save / apply / rename / delete).

### Dashboard & Statistics

An analytics dashboard at `/dashboard` shows:

- **Summary counters** — total items, albums, sets in progress, and countries represented, with animated number transitions.
- **Recent activity** — the most recently added items.
- **Surprise me** — a randomly selected item from the collection as a discovery prompt.
- **Four interactive charts** — breakdown by condition, decade of origin, item type, and country — each filterable by:
  - Last 30 days
  - This year
  - All time
  - **Custom date range** — a month/year start + end picker
- **Quirky stats** — fun facts generated from collection data (rarest condition, most-represented decade, etc.).
- **Set completion progress** — a per-set progress bar for every official set currently being tracked.
- **Achievements** — milestone badges unlocked as the collection grows.

### Research Module

A dedicated research workspace for supporting materials:

- **Notes** — freeform research notes linked to items or standalone.
- **Documents** — full OCR'd documents with embedded semantic search, ingested via a background worker pipeline.
- **Saved Pages** — web page bookmarks with full scraped content and vector embeddings for semantic retrieval.
- **Images** — standalone research image references.
- **Knowledge Articles** — a wiki-style repository of user-authored historical articles, searchable by content embedding.
- **Research Wishlist** — a queue of items to acquire or research further.

### AI Assistant

A global in-app chat assistant available on any page, powered by the user's choice of model:

| Model | Provider | Strength |
|---|---|---|
| Claude Sonnet 4 | Anthropic | Best for historical analysis |
| GPT-4o | OpenAI | Versatile and fast |
| Gemini 2.0 Flash | Google | Great for research |
| Llama 3.1 405B | Meta | Open-source powerhouse |

The assistant has access to the user's full collection context and knowledge base and can answer questions about specific items or the collection as a whole.

### Item Detail View

Each item's detail page provides:

- Front/back **flip-card** with 3D animation.
- **Zoomable** high-resolution image lightbox.
- All AI-extracted metadata displayed inline with **one-click editing**.
- Tag management — add, remove, and browse suggested tags.
- Entity list with relationship descriptions.
- Full back transcription with postmark and address parsing.
- **Album assignment** — add to an existing album or create a new one inline.
- **Official set slot assignment** — assign the item to a specific position in a curated official checklist.
- AI re-analysis controls per individual section.
- Colorization launch and side-by-side comparison.
- Per-item AI assistant chat.
- Print view.

### Admin Tools

Gated to users with the `admin` role:

- **Tag Candidates** — AI-proposed tags that didn't match the controlled vocabulary queue here for review; admins can promote a candidate with a chosen category or delete it.
- **Set Proposals** — community-contributed definitions for new official sets, reviewed before publication.
- **AI Quality** — manual regression suite for evaluating prompt changes against a golden fixture library (`pnpm test:ai`).
- **Embedding Stats** — coverage metrics for the vector embedding pipeline.

---

## Tech Stack

### Frontend (`artifacts/ephemeratus`)

- **React 19** + **Vite**
- **TypeScript**
- **Wouter** — lightweight client-side routing
- **TanStack Query** — server state and caching (hooks auto-generated from OpenAPI spec)
- **shadcn/ui** + **Tailwind CSS** — component library and styling
- **Recharts** — dashboard charts
- **Framer Motion** — animations and transitions

### Backend (`artifacts/api-server`)

- **Node.js** + **Express**
- **TypeScript**
- **Drizzle ORM** + **PostgreSQL**
- **Zod** — request/response validation (schemas auto-generated from OpenAPI spec)
- **Clerk** — authentication and user management
- **UploadThing** — image storage
- **Pino** — structured logging

### AI & External Services

| Service | Usage |
|---|---|
| Anthropic Claude claude-sonnet-4 | Vision analysis — metadata, transcription, historical context, visual search |
| OpenAI `text-embedding-3-small` | Semantic search vector embeddings |
| Poe API (Replicate-backed) | Image colorization, upscaling, multi-model AI assistant |

### Shared Libraries

| Package | Contents |
|---|---|
| `lib/db` | Drizzle schema and database connection |
| `lib/api-zod` | Auto-generated Zod schemas from the OpenAPI spec |
| `lib/api-client-react` | Auto-generated TanStack Query hooks |

### Tooling

- **pnpm workspaces** — monorepo management
- **Orval** — OpenAPI → Zod + React Query codegen
- **Vitest** — unit, integration, and component tests
- **ESLint** + **Prettier** — linting and formatting
- **Husky** + **lint-staged** — pre-commit hooks

---

## Project Structure

```
ephemeratus/
├── artifacts/
│   ├── ephemeratus/        # React + Vite frontend
│   └── api-server/         # Express + Drizzle API
├── lib/
│   ├── db/                 # Shared Drizzle schema + migrations
│   ├── api-zod/            # Generated Zod schemas
│   └── api-client-react/   # Generated React Query hooks
├── scripts/                # Seed and backfill utilities
├── tests/
│   ├── unit/               # Pure logic tests
│   ├── integration/        # HTTP-level route tests (supertest)
│   └── components/         # React component tests (happy-dom)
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
| `DATABASE_URL` | ✅ | PostgreSQL connection string |
| `CLERK_SECRET_KEY` | ✅ | Clerk backend secret |
| `VITE_CLERK_PUBLISHABLE_KEY` | ✅ | Clerk frontend publishable key |
| `ANTHROPIC_API_KEY` | ✅ | Claude vision analysis |
| `UPLOADTHING_SECRET` | ✅ | Image storage |
| `SESSION_SECRET` | ✅ | Session signing |
| `OPENAI_API_KEY` | Optional | Text embeddings — search degrades gracefully without it |
| `POE_API_KEY` | Optional | AI colorization and multi-model assistant |
| `WORKER_SECRET` | Optional | Internal background worker authentication |
| `ALLOWED_EMAILS` | Optional | Comma-separated closed-beta allowlist (empty = open access) |

### Installation

```bash
pnpm install
```

### Database Setup

```bash
# Apply schema migrations
psql "$DATABASE_URL" -f lib/db/migrations/0000_initial.sql
psql "$DATABASE_URL" -f lib/db/migrations/0001_rename_tables.sql

# Optional: seed reference data
pnpm --filter @workspace/scripts run seed:official-sets   # curated sets
pnpm --filter @workspace/scripts run seed:stamps          # stamp reference data
pnpm --filter @workspace/scripts run seed:postcards       # postcard series
```

### Development

```bash
# API server
pnpm --filter @workspace/api-server run dev

# Frontend (separate terminal)
pnpm --filter @workspace/ephemeratus run dev
```

A shared reverse proxy routes `/api` to the API server and `/` to the Vite frontend.

### Regenerate API Client

After modifying the OpenAPI spec:

```bash
pnpm run codegen
```

### Admin Access

After signing in at least once (so the user row exists), promote an account:

```sql
UPDATE users SET role = 'admin' WHERE email = 'you@example.com';
```

---

## API Overview

All endpoints are under `/api` and require Clerk authentication unless noted.

| Resource | Methods & Path |
|---|---|
| Items | `GET POST /api/items` · `GET PATCH DELETE /api/items/:id` |
| Analysis | `POST /api/items/:id/analyze` |
| Colorization | `POST /api/items/:id/colorize` · `POST /api/items/:id/colorize/save` · `DELETE /api/items/:id/colorize` |
| Albums | `GET POST /api/albums` · `GET PATCH DELETE /api/albums/:id` |
| Personal Sets | `GET POST /api/sets` · `GET PATCH DELETE /api/sets/:id` · `GET /api/sets/:id/items` |
| Item ↔ Set | `PUT DELETE /api/items/:id/sets/:setId` |
| Official Sets | `GET /api/official-sets` · `GET /api/official-sets/tracking` · `GET /api/official-sets/:id/coin-book` · `POST DELETE /api/official-sets/:id/collect` · `POST DELETE /api/official-sets/:id/positions/:positionId/assign` |
| Saved Views | `GET POST /api/collection-views` · `PATCH DELETE /api/collection-views/:id` |
| Search | `GET /api/search?q=` · `POST /api/search/visual` |
| Stats | `GET /api/stats/by-condition` · `/by-decade` · `/by-type` · `/by-country` (all accept `?from=&to=` ISO params) |
| Knowledge | `GET POST /api/knowledge/articles` · `GET POST /api/research/notes` · `/documents` · `/pages` · `/images` |
| Assistant | `GET /api/assistant/models` · `POST /api/assistant/chat` |
| Tag Candidates | `GET /api/tag-candidates` · `POST /api/tag-candidates/:id/promote` · `DELETE /api/tag-candidates/:id` |
| Health | `GET /api/health` |

---

## Testing

```bash
pnpm test              # Vitest watch mode
pnpm test:run          # Single CI run
pnpm test:coverage     # v8 coverage report (≥60% statements/lines/functions, ≥50% branches)
pnpm run validate      # Typecheck + lint + format + tests — full pre-ship gate
```

**AI vision regression suite** (requires `POE_API_KEY`, makes real API calls — run on demand, not in CI):

```bash
pnpm test:ai
```

Test isolation: each run spins up an ephemeral Postgres schema and truncates all tables before each test case.

---

## Closed Beta

Access is gated at two layers:

1. **Clerk Restricted mode** — blocks new sign-ups for non-allowlisted emails at the auth layer.
2. **`ALLOWED_EMAILS` env var** — runtime allowlist checked by the API on every request (empty = no restriction).

Admins always bypass the allowlist. Unauthenticated requests fall through to their own `401` responses so the beta gate never masks auth errors.

---

## License

MIT
