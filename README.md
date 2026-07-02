# HillsQuills — Mountain Chronicles

> A regional digital newsroom platform for Uttarakhand, delivering local news across Kumaon and Garhwal with an editorial CMS, region-aware discovery, and SEO-first publishing.

<p align="center">
  <img src="doc/home_page.png" alt="HillsQuills home page" width="820" />
</p>

---

## About This Showcase

This repository is published as a **client showcase** by our tech consultancy with the explicit permission of the client. It demonstrates our approach to building production-grade, SEO-heavy content platforms using a modern React/Next.js stack, a component-driven design system, and a full editorial workflow.

**Client:** HillsQuills — a regional news publication covering Uttarakhand
**Type:** Full-stack news & content management platform (this repo is the frontend)
**Status:** Production
**Stack:** Next.js 15 (App Router) · React 19 · TypeScript · Redux Toolkit · TanStack Query · Tailwind CSS v4 · Radix UI · Zod

---

## Product Overview

HillsQuills is a two-sided publishing platform:

1. **Public reader experience** — a fast, SEO-optimized news site with region-aware navigation (Kumaon / Garhwal / district-level), category browsing, tags, top-news carousel, article detail pages, an About-the-Author sidebar, and web stories.
2. **Editorial admin panel** — a role-gated CMS where authors and editors create, edit, tag, categorize, and publish articles and web stories, manage authors, and review analytics.

### Key Capabilities

- **Region-first information architecture** — content is organized around Uttarakhand's two divisions and 13 districts so readers land on relevant local news immediately.
- **Rich article authoring** — Markdown/WYSIWYG editor (`@uiw/react-md-editor`), cover-image upload with client-side compression, tag input, region & category selectors, draft/approval workflow.
- **SEO & discoverability** — server-rendered pages, dynamic `sitemap.ts`, dedicated `news-sitemap.xml`, `robots.ts`, per-page metadata, and semantic HTML for article structure.
- **Web Stories** — AMP-style tap-through stories as a first-class content type alongside long-form articles.
- **Author profiles** — dedicated author pages with bio and article history.
- **Analytics dashboard** — surface content and engagement metrics inside the admin panel.
- **Auth & roles** — separate login flow for admin/editor access to the CMS.

---

## Screenshots

### Public site

| Home page | Section (Top News) |
|---|---|
| ![Home](doc/home_page.png) | ![Section page](doc/section_page.png) |

**Article detail** — clean reading layout with region + category badges, author card, share actions, and a "More Stories" grid.

![Article page](doc/article_page.png)

### Admin / editorial panel

| Articles management | Create article |
|---|---|
| ![Admin panel — articles list](doc/admin_panel.png) | ![Create article](doc/create_article.png) |

**Update article** — inline dialog editor with full metadata, cover image preview, tags, region/category, and reset-to-original.

![Edit article](doc/edit_article.png)

---

## Architecture

HillsQuills follows a **feature-sliced** frontend architecture on top of the Next.js App Router. Data flow is split cleanly between server-rendered content (for SEO) and client-side interactivity (for the admin CMS and dynamic UI).

```mermaid
flowchart LR
  subgraph Client["Browser"]
    R["Reader<br/>(public)"]
    E["Editor / Admin<br/>(authenticated)"]
  end

  subgraph Next["Next.js 15 App Router (this repo)"]
    direction TB
    PubRoutes["Public routes<br/>/, /top-news, /kumaon,<br/>/garhwal, /region, /category,<br/>/articles/[id], /author, /tags,<br/>/web-stories"]
    AdminRoutes["Admin routes<br/>/admin, /login"]
    Features["Feature slices<br/>features/article<br/>features/author<br/>features/web-story<br/>features/auth"]
    UI["Design system<br/>components/ui (Radix + Tailwind)<br/>components/molecules"]
    State["State & data<br/>Redux Toolkit • TanStack Query<br/>Zod schemas • React Hooks"]
    SEO["SEO<br/>sitemap.ts • news-sitemap.xml<br/>robots.ts • metadata"]
  end

  subgraph Backend["Backend Services (separate repo)"]
    API["REST API<br/>Articles • Authors • Auth • Media"]
    DB[("Database")]
    Storage[("Object Storage<br/>cover images")]
  end

  R -->|SSR / ISR| PubRoutes
  E -->|CSR after login| AdminRoutes
  PubRoutes --> Features
  AdminRoutes --> Features
  Features --> UI
  Features --> State
  PubRoutes --> SEO
  State -->|HTTPS / JSON| API
  API --> DB
  API --> Storage
  Features -->|image upload<br/>(compressed client-side)| API
```

### Editorial workflow

```mermaid
sequenceDiagram
  autonumber
  actor Editor
  participant Admin as Admin UI (Next.js)
  participant Q as TanStack Query
  participant API as Backend API
  participant Store as Object Storage
  actor Reader

  Editor->>Admin: Log in
  Admin->>API: POST /auth/login
  API-->>Admin: JWT / session
  Editor->>Admin: Create article (title, body, tags, region, category)
  Editor->>Admin: Upload cover image
  Admin->>Admin: Compress image (browser-image-compression)
  Admin->>API: POST /media (multipart)
  API->>Store: Persist image
  API-->>Admin: Image URL
  Admin->>API: POST /articles (status = pending)
  API-->>Q: Invalidate article lists
  Editor->>Admin: Approve / publish
  Admin->>API: PATCH /articles/:id { status: approved }
  Reader->>Admin: Visit / (SSR)
  Admin->>API: GET /articles?region=...
  API-->>Admin: Article payload
  Admin-->>Reader: Fully-rendered HTML + metadata
```

### Directory layout

```
src/
├── app/                    # Next.js App Router (routes + SEO manifests)
│   ├── admin/              # Editorial CMS (auth-gated)
│   ├── articles/[id]/      # Article detail pages
│   ├── author/             # Author profiles
│   ├── category/           # Category listing pages
│   ├── region/             # Region hub (Uttarakhand districts)
│   ├── kumaon/  garhwal/   # Division-level landing pages
│   ├── tags/               # Tag-filtered feeds
│   ├── top-news/           # Curated top-news section
│   ├── web-stories/        # Tap-through web stories
│   ├── login/              # Admin login
│   ├── sitemap.ts          # Dynamic sitemap
│   ├── news-sitemap.xml/   # Google News sitemap route
│   ├── robots.ts
│   ├── layout.tsx          # Root layout, fonts, theme, providers
│   └── provider.tsx        # Redux + React Query providers
│
├── features/               # Feature-sliced domain modules
│   ├── article/            # Article CRUD, editor, list, detail hooks
│   ├── author/             # Author profile & management
│   ├── web-story/          # Web-story authoring & playback
│   └── auth/               # Login, session, role gating
│
├── components/
│   ├── ui/                 # Design-system primitives (Radix + Tailwind)
│   └── molecules/          # Composite building blocks
│
├── hooks/                  # Cross-cutting React hooks
├── lib/                    # Utilities (formatting, http client, helpers)
├── types/                  # Shared TypeScript types & Zod schemas
└── test/                   # Vitest + Testing Library setup
```

### Design decisions

| Concern | Choice | Why |
|---|---|---|
| Framework | **Next.js 15 App Router** | Server components for SEO-critical pages, streaming, per-route metadata, native sitemap/robots. |
| Language | **TypeScript (strict)** with **Zod** | End-to-end type safety and runtime validation of API payloads. |
| Server-state | **TanStack Query** | Cache, background refetching, and optimistic mutations for the CMS. |
| Client-state | **Redux Toolkit** | Predictable state for auth session and editor UI state. |
| UI primitives | **Radix UI + Tailwind CSS v4** + `class-variance-authority` | Accessible, unstyled behavior + utility styling + typed variants. |
| Editor | **`@uiw/react-md-editor`** | Markdown authoring with live preview inside the admin panel. |
| Images | **`browser-image-compression`** | Compress cover images in the browser before upload to keep media light. |
| Testing | **Vitest**, **Testing Library**, **Cypress**, **Storybook** | Unit, integration, E2E, and visual regression coverage of the design system. |
| Theming | **`next-themes`** | Light/dark support baked into the design system. |

---

## Getting Started

Prerequisites: **Node 22.19.0** (pinned via Volta) and **npm** or **yarn**.

```bash
# Install
npm install

# Run the dev server (port 3001)
npm run dev

# Build & start
npm run build
npm run start
```

Open [http://localhost:3001](http://localhost:3001) to view the site.

> The frontend expects a running backend API. Configure the API base URL via your local environment configuration before running against non-mocked data.

### Scripts

| Script | Purpose |
|---|---|
| `npm run dev` | Next.js dev server on `:3001` |
| `npm run build` / `start` | Production build & serve |
| `npm run lint` | ESLint (Next config) |
| `npm run test` / `test:ui` | Vitest unit tests (headless / UI) |
| `npm run e2e` / `e2e:open` | Cypress end-to-end tests |
| `npm run storybook` | Storybook for the design system on `:6006` |
| `npm run build-storybook` | Static Storybook build |

---

## Quality & Tooling

- **Type-safe API contracts** with Zod schemas mirrored to TypeScript types.
- **Component-driven development** via Storybook with a11y, docs, and Vitest addons.
- **Unit + integration tests** with Vitest, Testing Library, and MSW for network mocking.
- **End-to-end tests** with Cypress against a real Next.js dev server.
- **Formatting** with Prettier (+ Tailwind class sorting) and ESLint via `eslint-config-next`.
- **Accessibility** — Radix primitives, semantic markup, and Storybook a11y addon in CI.

---

## About the Consultancy

This project was designed, built, and shipped by our consultancy team as an end-to-end engagement — product discovery, UX, design system, frontend, backend integration, SEO, deployment, and handover. HillsQuills has graciously permitted us to open a redacted copy of the frontend as a portfolio piece.

If you're building a content platform, regional publication, or editorial CMS and want a similar outcome, [get in touch](#).

---

## License

Source code in this repository is released for **portfolio and educational reference only**. The HillsQuills brand, logo, editorial content, and photographs shown in the screenshots remain the property of the client and may not be reused.
