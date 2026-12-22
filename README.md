# Genify (vibe)

An AI-powered "vibe coding" application: users describe an app or website in natural language, and a multi-agent AI system generates a working Next.js application inside an isolated E2B sandbox, then serves a live preview and the generated source code back to the user.

The product is branded **Genify** in the UI (`/logo.svg`, "Genify" text in the navbar and assistant messages), while the package name and Inngest client ID remain `vibe` / `vibe-development`.

## Table of Contents

- [Project Overview](#project-overview)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [System Architecture](#system-architecture)
- [Repository Structure](#repository-structure)
- [Application Workflow](#application-workflow)
- [Frontend Documentation](#frontend-documentation)
- [Backend Documentation](#backend-documentation)
- [API Reference](#api-reference)
- [Database Architecture](#database-architecture)
- [Authentication & Authorization](#authentication--authorization)
- [External Integrations](#external-integrations)
- [Environment Variables](#environment-variables)
- [Installation & Local Development](#installation--local-development)
- [Available Scripts & Commands](#available-scripts--commands)
- [Testing Strategy](#testing-strategy)
- [Deployment & Production](#deployment--production)
- [Error Handling & Observability](#error-handling--observability)
- [Security Considerations](#security-considerations)
- [Known Limitations & Future Improvements](#known-limitations--future-improvements)
- [Troubleshooting](#troubleshooting)
- [Contribution Guidelines](#contribution-guidelines)
- [License](#license)

---

## Project Overview

**Genify** lets a user type a prompt such as "Build a Netflix clone" and have an AI agent build a complete Next.js web application in a remote sandbox. Each request produces a **project** containing a conversation of **messages**; successful generations produce a **fragment** — a titled, sandbox-hosted preview URL plus the full set of generated files, which the user can preview in an iframe or browse in a code viewer.

### Problem statement

Converting a natural-language description into a runnable web application normally requires scaffolding a project, installing dependencies, iterating on code, and running a dev server. Genify automates this end-to-end: an LLM agent writes files, installs packages, and the sandbox already runs a dev server on port 3000 that is exposed via a public HTTPS URL.

### Core capabilities

- Natural-language-to-application generation using Gemini 2.5 Flash via `@inngest/agent-kit`.
- Isolated code execution in E2B sandboxes (template `vibe-nextjs-00001`).
- Persistent projects with chat-style message history.
- Live preview of generated apps in a sandboxed iframe.
- Source-code browsing with syntax highlighting.
- Credit-based usage limits (free vs. Clerk "pro" plan).
- Clerk-powered authentication and a Clerk-hosted pricing table.

### Target users

Individuals and developers who want to prototype or generate small web apps from prompts without setting up a local toolchain.

---

## Features

### Implemented functionality

| Feature | Description | Where |
|---|---|---|
| Prompt-driven project creation | A single prompt creates a project, an initial user message, and triggers the agent | `src/modules/home/ui/components/project-form.tsx`, `src/modules/projects/server/procedures.ts` |
| Prompt templates | 8 preset prompts (Netflix clone, admin dashboard, kanban board, file manager, YouTube clone, store page, Airbnb clone, Spotify clone) | `src/modules/home/constants.ts` |
| Project list | Grid of the user's projects with relative "updated" timestamps | `src/modules/home/ui/components/project-list.tsx` |
| Conversational follow-ups | Users can send additional messages inside a project; full history is fed to the agent | `src/modules/messages/server/procedures.ts`, `src/modules/projects/ui/components/messages-container.tsx` |
| AI code generation | Agent writes/updates files and runs shell commands in an E2B sandbox | `src/inngest/functions.ts` |
| Live preview | Generated app served by the sandbox dev server, embedded in an `<iframe>` | `src/modules/projects/ui/components/fragment-web.tsx` |
| Code explorer | File tree + Prism.js syntax-highlighted viewer with copy-to-clipboard | `src/components/file-explorer.tsx`, `src/components/tree-view.tsx`, `src/components/code-view/index.tsx` |
| Usage/credit tracking | Per-user credit quotas persisted in Postgres via `rate-limiter-flexible` | `src/lib/usage.ts` |
| Clerk authentication | Sign-in/sign-up pages, middleware protection, `UserButton`, Clerk `PricingTable` for the "pro" plan | `src/middleware.ts`, `src/app/(home)/sign-in`, `src/app/(home)/sign-up`, `src/app/(home)/pricing` |
| Dark mode | `next-themes` with light/dark/system; propagated to Clerk components | `src/app/layout.tsx`, `src/hooks/use-current-theme.ts` |
| Polling-based updates | Messages are refetched every 5 s while a project is open | `src/modules/projects/ui/components/messages-container.tsx` |

### Partially implemented / notable behavior

- **Agent "response" generator is wired incorrectly**: `responseGenerator` is created but `fragmentTitleGenerator.run(...)` is invoked a second time instead of `responseGenerator.run(...)`, so the assistant message content is actually generated by the title prompt. See `src/inngest/functions.ts` lines ~226–231.
- **Polling instead of realtime**: updates arrive via a 5-second `refetchInterval`; there is no websocket/SSE subscription.
- **Sandbox lifecycle**: sandboxes are created per run with a 30-minute timeout; there is no explicit pause/resume or cleanup job in the codebase.

### Planned / missing functionality

- No project deletion, renaming, or message deletion endpoints exist.
- No seed script, test suite, CI pipeline, Dockerfile for the app itself, or health-check endpoint.

---

## Technology Stack

| Technology | Version | Purpose | Where used |
|---|---|---|---|
| Next.js (App Router) | 15.3.4 | Web framework, SSR/SSG, API routes | `src/app/**` |
| React | ^19.0.0 | UI runtime | throughout `src/` |
| TypeScript | ^5 | Language | `tsconfig.json`, all `src/` |
| tRPC | ^11.6.0 (+ `@trpc/tanstack-react-query`) | Type-safe API layer | `src/trpc/**`, `src/modules/*/server/procedures.ts` |
| TanStack React Query | ^5.90.2 | Server-state cache, hydration | `src/trpc/client.tsx`, `src/trpc/query-client.ts` |
| Clerk (`@clerk/nextjs`, `@clerk/themes`) | ^6.33.6 / ^2.4.27 | Auth, user management, pricing table | `src/middleware.ts`, layouts, sign-in/up pages |
| Prisma + `@prisma/client` | ^6.17.1 | PostgreSQL ORM | `src/lib/db.ts`, `prisma/schema.prisma` |
| PostgreSQL | — | Primary datastore | Prisma datasource |
| Inngest (`inngest`, `@inngest/agent-kit`) | ^3.44.0 / ^0.13.0 | Durable background jobs + agent orchestration | `src/inngest/**`, `src/app/api/inngest/route.ts` |
| E2B Code Interpreter (`@e2b/code-interpreter`) | ^2.0.0 | Remote sandboxed Next.js environments | `src/inngest/functions.ts`, `src/inngest/utills.ts` |
| Google Gemini (`gemini-2.5-flash`) | via agent-kit | LLM powering the coding agent | `src/inngest/functions.ts`, `src/prompt.ts` |
| Tailwind CSS | ^4 (`@tailwindcss/postcss`) | Styling | `src/app/globals.css`, all components |
| shadcn/ui (new-york style, neutral base) | — | Component library (~50 primitives) | `src/components/ui/**`, `components.json` |
| Radix UI primitives | various | Headless UI primitives under shadcn | `src/components/ui/**` |
| react-hook-form + zod + `@hookform/resolvers` | ^7.63.0 / ^4.1.11 / ^5.2.2 | Form state + validation | `project-form.tsx`, `message-form.tsx` |
| Prism.js | ^1.30.0 | Syntax highlighting in code viewer | `src/components/code-view/index.tsx` |
| rate-limiter-flexible | ^8.1.0 | Credit/quota enforcement backed by Prisma | `src/lib/usage.ts` |
| random-word-slugs | ^0.1.7 | Project name generation (kebab-case, 2 words) | `src/modules/projects/server/procedures.ts` |
| next-themes | ^0.4.6 | Dark/light/system theming | `src/app/layout.tsx` |
| sonner | ^2.0.7 | Toast notifications | forms, `components/ui/sonner.tsx` |
| react-error-boundary | ^6.0.0 | Error boundaries around project view | `src/app/projects/[projectId]/page.tsx`, `project-view.tsx` |
| superjson | ^2.2.2 | tRPC/React Query serialization | `src/trpc/*` |
| lucide-react | ^0.544.0 | Icons | throughout UI |
| date-fns | ^4.1.0 | Date formatting/durations | project list, usage, message card |
| Node.js (sandbox image) | node:21-slim | E2B sandbox base image | `sandbox-tempelates/nextjs/e2b.Dockerfile` |
| Next.js (sandbox template) | 15.3.3 | Scaffolded inside E2B sandboxes | `sandbox-tempelates/nextjs/e2b.Dockerfile` |
| shadcn CLI | 2.6.3 | Pre-installs all shadcn components in sandbox | `sandbox-tempelates/nextjs/e2b.Dockerfile` |

---

## System Architecture

### High-level architecture

```mermaid
flowchart LR
    subgraph Client["Browser (Next.js client)"]
        UI["React UI<br/>(App Router pages, shadcn/ui)"]
        RQ["TanStack Query + tRPC client"]
    end

    subgraph Next["Next.js Server (this repo)"]
        MW["Clerk middleware<br/>(src/middleware.ts)"]
        TRPC["tRPC handler<br/>/api/trpc/[trpc]"]
        INNGEST_API["Inngest serve<br/>/api/inngest"]
        TRPC_PROC["Routers: projects / messages / usage"]
        PRISMA["Prisma client<br/>(singleton)"]
    end

    subgraph Async["Inngest function runtime"]
        FN["code-agent/run<br/>codeAgentFunction"]
        AGENT["agent-kit network<br/>+ Gemini 2.5 Flash"]
    end

    subgraph External["External services"]
        CLERK["Clerk<br/>(auth + billing)"]
        PG[("PostgreSQL")]
        E2B["E2B sandbox<br/>vibe-nextjs-00001<br/>Next dev server :3000"]
        GEMINI["Google Gemini API"]
        INNGEST_CLOUD["Inngest Cloud<br/>(event queue + scheduling)"]
    end

    UI --> RQ
    RQ -->|"batched tRPC calls"| TRPC
    MW --> TRPC
    TRPC --> TRPC_PROC
    TRPC_PROC --> PRISMA
    TRPC_PROC -->|"inngest.send('code-agent/run')"| INNGEST_CLOUD
    INNGEST_CLOUD -->|"invoke"| INNGEST_API
    INNGEST_API --> FN
    FN --> AGENT
    AGENT --> GEMINI
    FN -->|"Sandbox.create / connect"| E2B
    FN --> PRISMA
    PRISMA --> PG
    CLERK -.->|"auth() in context & middleware"| TRPC_PROC
    E2B -->|"public HTTPS preview URL"| UI
```

### Component responsibilities

- **Next.js app (`src/app`)**: renders pages, hosts two API routes (`/api/trpc/[trpc]`, `/api/inngest`), and runs Clerk middleware for route protection.
- **tRPC layer (`src/trpc`, `src/modules/*/server`)**: type-safe procedures for projects, messages, and usage; all data mutations are `protectedProcedure`s.
- **Inngest function (`src/inngest/functions.ts`)**: the `code-agent` durable function — creates a sandbox, loads conversation history, runs the agent network, persists results.
- **AI agent (`@inngest/agent-kit`)**: a single-agent "network" (`codeagent`) with three tools (`terminal`, `createOrUpdateFiles`, `readFiles`) plus two one-shot helper agents for fragment title and user-facing response generation.
- **E2B sandbox**: a prebuilt template containing a Next.js 15.3.3 + shadcn app with a dev server already running on port 3000; exposed publicly via `sandbox.getHost(3000)`.
- **PostgreSQL via Prisma**: stores projects, messages, fragments (generated files + sandbox URL), and the `Usage` table used by the rate limiter.

### Communication patterns

- Client → server: batched tRPC over HTTP (`httpBatchLink`, superjson transformer).
- Server → background: `inngest.send({ name: "code-agent/run", data: { value, projectId } })` from `projects.create` and `messages.create`.
- Background → database: Prisma writes inside `step.run` blocks (durable, retryable).
- Background → sandbox: E2B SDK (`Sandbox.create`, `Sandbox.connect`, `commands.run`, `files.read/write`, `getHost`).
- UI → sandbox preview: plain `<iframe src={fragment.SandboxUrl}>`.
- Real-time feel: React Query polling every 5 s on `messages.getMany`.

---

## Repository Structure

```
vibe/
├── README.md                     # This file
├── package.json                  # Scripts + dependencies (npm)
├── package-lock.json
├── next.config.ts                # Empty Next.js config
├── tsconfig.json                 # Strict TS; "@/*" -> "./src/*"
├── components.json               # shadcn/ui config (new-york, neutral, lucide)
├── postcss.config.mjs            # @tailwindcss/postcss (Tailwind v4)
├── .gitignore                    # Ignores .env*, /src/generated/prisma, .next, etc.
├── .vscode/settings.json         # Workspace TS SDK
├── public/                       # Static assets (logo.svg, svgs, favicon in app/)
├── prisma/
│   ├── schema.prisma             # Project, Message, Fragment, Usage models
│   └── migrations/               # 5 migrations (see Database Architecture)
├── sandbox-tempelates/           # [sic] E2B template assets
│   └── nextjs/
│       ├── e2b.toml              # Template name/id, team id, start cmd
│       ├── e2b.Dockerfile        # node:21-slim + create-next-app@15.3.3 + shadcn
│       └── compile_page.sh       # start cmd: waits for :3000 then next dev --turbopack
└── src/
    ├── middleware.ts             # Clerk middleware; public vs protected routes
    ├── prompt.ts                 # PROMPT, RESPONSE_PROMPT, FRAGMENT_TITLE_PROMPT
    ├── type.ts                   # TreeItem recursive type for file tree
    ├── app/
    │   ├── layout.tsx            # Root: ClerkProvider > TRPCReactProvider > ThemeProvider
    │   ├── error.tsx             # Global error boundary page
    │   ├── globals.css           # Tailwind v4 theme + shadcn tokens
    │   ├── favicon.ico
    │   ├── (home)/               # Route group with navbar layout
    │   │   ├── layout.tsx        # Navbar + dot-grid background
    │   │   ├── page.tsx          # Home: hero + ProjectForm + ProjectList
    │   │   ├── pricing/page.tsx  # Clerk PricingTable
    │   │   ├── sign-in/[[...sign-in]]/page.tsx
    │   │   └── sign-up/[[...sign-up]]/page.tsx
    │   ├── projects/[projectId]/page.tsx  # Server component; prefetches queries
    │   └── api/
    │       ├── trpc/[trpc]/route.ts       # tRPC fetch adapter (GET, POST)
    │       └── inngest/route.ts           # Inngest serve (GET, POST, PUT)
    ├── trpc/
    │   ├── init.ts               # Context (Clerk auth), isAuthed middleware, procedures
    │   ├── routers/_app.ts       # appRouter = messages + projects + usage
    │   ├── client.tsx            # Browser tRPC + React Query provider
    │   ├── server.tsx            # Server-only options proxy + caller
    │   └── query-client.ts       # QueryClient factory (staleTime 30s, superjson)
    ├── modules/
    │   ├── home/
    │   │   ├── constants.ts      # PROJECT_TEMPLATES
    │   │   └── ui/components/    # navbar, project-form, project-list
    │   ├── messages/server/procedures.ts
    │   ├── projects/
    │   │   ├── server/procedures.ts
    │   │   └── ui/{components,views}/  # project-view, messages-container,
    │   │                                # message-card, message-form, message-loading,
    │   │                                # project-header, fragment-web, usage
    │   └── usage/server/procedures.ts
    ├── inngest/
    │   ├── client.ts             # new Inngest({ id: "vibe-development" })
    │   ├── functions.ts          # codeAgentFunction (the agent pipeline)
    │   ├── types.ts              # SANDBOX_TIMEOUT = 30 min
    │   └── utills.ts             # [sic] getSandbox, lastAssistantTextMeassageContent,
    │                             #       parseAgentOutput helpers
    ├── lib/
    │   ├── db.ts                 # PrismaClient singleton
    │   ├── usage.ts              # Credit constants + consumeCredits/getUsageStatus
    │   └── utils.ts              # cn() + convertFilesToTreeItems()
    ├── components/
    │   ├── ui/                   # ~50 shadcn/ui primitives (auto-generated)
    │   ├── code-view/            # Prism.js highlighted <pre><code>
    │   ├── file-explorer.tsx     # Resizable tree + code view
    │   ├── tree-view.tsx         # Collapsible folder/file tree (Sidebar-based)
    │   ├── hint.tsx              # Tooltip wrapper
    │   └── user-control.tsx      # Clerk UserButton wrapper
    └── hooks/
        ├── use-current-theme.ts  # Resolves next-themes theme/systemTheme
        ├── use-mobile.ts         # <768px breakpoint detector
        └── use-scroll.ts         # scrollY > threshold detector (navbar)
```

---

## Application Workflow

### Startup

1. `npm run dev` → `next dev --turbopack`.
2. Root layout mounts `ClerkProvider`, `TRPCReactProvider` (React Query + tRPC), `ThemeProvider`, and the sonner `Toaster`.
3. `src/middleware.ts` runs `clerkMiddleware` on every matched request: public routes pass through; everything else calls `auth.protect()`.
4. Inngest functions are served at `GET/POST/PUT /api/inngest` via `inngest/next`'s `serve()`.

### Creating a project (primary flow)

```mermaid
sequenceDiagram
    participant U as User (browser)
    participant N as Next.js server
    participant T as tRPC (projects.create)
    participant DB as PostgreSQL
    participant I as Inngest Cloud
    participant F as code-agent function
    participant E as E2B sandbox
    participant G as Gemini 2.5 Flash

    U->>N: Submit prompt (ProjectForm)
    N->>T: projects.create { value }
    T->>T: consumeCredits() (rate-limiter-flexible → Usage table)
    T->>DB: Project.create (name = generateSlug(2)) + nested Message.create (USER)
    T->>I: send "code-agent/run" { value, projectId }
    T-->>U: created Project → router.push(/projects/:id)
    I->>F: invoke function
    F->>E: Sandbox.create("vibe-nextjs-00001"), setTimeout(30 min)
    F->>DB: load prior messages → agent state
    F->>G: agent network.run(prompt) — up to 15 iterations
    Note over G,E: agent calls terminal / createOrUpdateFiles / readFiles tools
    G-->>F: state.summary (<task_summary>) + state.files
    F->>G: fragment-title agent → title; response agent → reply text
    F->>E: sandbox.getHost(3000) → https://<host>
    F->>DB: Message.create (ASSISTANT, RESULT) + Fragment.create (url, title, files)
    U->>N: polls messages.getMany every 5 s → sees new fragment
    U->>E: iframe loads sandbox URL (live app preview)
```

### Sending a follow-up message

`messages.create` validates project ownership, consumes 1 credit, inserts a `USER` message, and fires the same `code-agent/run` event. The function reloads **all** prior messages for the project (ordered by `createdAt`) into the agent state, so the agent has full conversational context plus the accumulated `files` state is **not** persisted between runs — each run starts with `files: {}` (a new sandbox is created each time; see Limitations).

### Error path

If the agent finishes with no `<task_summary>` or no files, `save-result` writes an `ASSISTANT` message with `type: "ERROR"` and content `"Something went wrong. please try again"` instead of a fragment. The UI renders `ERROR` messages in red.

---

## Frontend Documentation

### Routing

| Route | File | Auth | Description |
|---|---|---|---|
| `/` | `src/app/(home)/page.tsx` | Public (middleware); mutations require sign-in | Hero + `ProjectForm` + `ProjectList` |
| `/pricing` | `src/app/(home)/pricing/page.tsx` | Public | Clerk `PricingTable` |
| `/sign-in/[[...sign-in]]` | `src/app/(home)/sign-in/[[...sign-in]]/page.tsx` | Public | Clerk `SignIn` |
| `/sign-up/[[...sign-up]]` | `src/app/(home)/sign-up/[[...sign-up]]/page.tsx` | Public | Clerk `SignUp` |
| `/projects/[projectId]` | `src/app/projects/[projectId]/page.tsx` | Protected | Project workspace |

The `(home)` route group shares a layout with the fixed `Navbar` and a dot-grid background. `/projects/[projectId]` is a **server component** that prefetches `messages.getMany` and `projects.getOne` into the React Query cache, then hydrates a client `ProjectView` inside `HydrationBoundary` + `ErrorBoundary` + `Suspense`.

### Project workspace (`ProjectView`)

- `ResizablePanelGroup` splits the screen: left panel (~35%) holds `ProjectHeader` (project name dropdown, "Go to Dashboard", theme switcher) and `MessagesContainer`; right panel (~65%) holds `Tabs` for **Demo** (iframe preview via `FragmentWeb`) and **Code** (`FileExplorer`), plus an "Upgrade" button for non-pro users and the `UserControl` `UserButton`.
- `MessagesContainer` polls `messages.getMany` every **5 s**, auto-scrolls to the bottom, auto-selects the newest assistant fragment, and shows `MessageLoading` (rotating status text every 2 s) while the last message is from the user.
- `MessageCard` renders right-aligned user bubbles, left-aligned assistant messages with the Genify logo and hover timestamp, clickable `FragmentCard`s, and red styling for `ERROR` type.
- `FragmentWeb` embeds `fragment.SandboxUrl` in an iframe (`sandbox="allow-forms allow-scripts allow-same-origin"`) with refresh (key bump), copy-URL, and open-in-new-tab controls.
- `FileExplorer` converts the `files` JSON map to a tree (`convertFilesToTreeItems`), renders it in `TreeView`, and shows the selected file in `CodeView` (Prism.js; language guessed from extension). A breadcrumb collapses long paths with an ellipsis after 4 segments.
- `Usage` shows `remainingPoints`, formatted reset countdown (`msBeforeNext` → months/days/hours via date-fns), and an Upgrade link for free users.

### State management & data fetching

- **Server state**: TanStack Query, configured in `src/trpc/query-client.ts` — `staleTime: 30s`, superjson serialization, pending queries dehydrated for SSR.
- **Client provider**: `TRPCReactProvider` in `src/trpc/client.tsx` — singleton browser `QueryClient`, `createTRPCClient` with `httpBatchLink` to `/api/trpc` (base URL `NEXT_PUBLIC_APP_URL` on the server, relative on the client).
- **Server proxy**: `src/trpc/server.tsx` exports a request-cached `trpc` options proxy and a `caller` for server components.
- **Mutations**: `projects.create` and `messages.create` invalidate `projects.getMany`, `messages.getMany`, and `usage.status`; failures toast via sonner, open Clerk sign-in on `UNAUTHORIZED`, and redirect to `/pricing` on `TOO_MANY_REQUESTS`.
- **Forms**: React Hook Form + zodResolver. Client schemas cap `value` at **1000 chars** (server allows 10000 — see Limitations). Submit via button or Ctrl/Cmd+Enter.

### Theming

`next-themes` `ThemeProvider` (`attribute="class"`, `defaultTheme="system"`, `enableSystem`, `disableTransitionOnChange`). `useCurrentTheme` resolves `system` → `systemTheme` so Clerk `SignIn`/`SignUp`/`PricingTable`/`UserButton` can apply the `dark` base theme from `@clerk/themes`.

---

## Backend Documentation

### Bootstrap

- `src/trpc/init.ts`: `createTRPCContext` (React `cache`d) calls Clerk `auth()` and exposes `{ auth }`. `initTRPC` uses the **superjson** transformer. `isAuthed` middleware throws `TRPCError UNAUTHORIZED` when `ctx.auth.userId` is absent; `protectedProcedure = t.procedure.use(isAuthed)`.
- `src/trpc/routers/_app.ts`: `appRouter` merges `messagesRouter`, `projectRouter`, `usageRouter`; `AppRouter` type is exported for the client.
- `src/app/api/trpc/[trpc]/route.ts`: `fetchRequestHandler` at endpoint `/api/trpc`, GET + POST.
- `src/lib/db.ts`: Prisma client singleton cached on `globalThis` outside production; generated client output is `src/generated/prisma` (gitignored, produced by `prisma generate` on `postinstall`).

### Routers & procedures

**`projects`** (`src/modules/projects/server/procedures.ts`)

| Procedure | Type | Input | Behavior |
|---|---|---|---|
| `getOne` | query | `{ id: string(min 1) }` | `project.findUnique({ id, userId })`; `NOT_FOUND` if missing/foreign |
| `getMany` | query | — | All projects for `ctx.auth.userId`, `updatedAt desc` |
| `create` | mutation | `{ value: string(1..10000) }` | `consumeCredits()` → `project.create` with `name = generateSlug(2, kebab)` and nested `USER`/`RESULT` message → `inngest.send("code-agent/run")` → returns project |

**`messages`** (`src/modules/messages/server/procedures.ts`)

| Procedure | Type | Input | Behavior |
|---|---|---|---|
| `getMany` | query | `{ projectId: string(min 1) }` | Messages where `projectId` matches **and** `project.userId` = caller; includes `fragment`; ordered by `updatedAt asc` |
| `create` | mutation | `{ value: string(1..10000), projectId: string(min 1) }` | Ownership check (`NOT_FOUND`) → `consumeCredits()` → insert `USER` message → `inngest.send("code-agent/run")` → returns message |

**`usage`** (`src/modules/usage/server/procedures.ts`)

| Procedure | Type | Input | Behavior |
|---|---|---|---|
| `status` | query | — | `getUsageStatus()` → `{ remainingPoints, msBeforeNext }` |

### Credit system (`src/lib/usage.ts`)

- Constants: `FREE_POINTS = 2`, `PRO_POINTS = 100`, `DURATION = 30 days` (seconds), `GENERATION_COST = 1`.
- `getUsageTracker()` builds a `RateLimiterPrisma` (table `Usage`) whose `points` depend on Clerk `has({ plan: "pro" })`.
- `consumeCredits()` consumes 1 point keyed by `userId`; on failure the callers translate non-`Error` throws into `TOO_MANY_REQUESTS` ("You have run out of credits") and `Error`s into `BAD_REQUEST`.
- `getUsageStatus()` returns `remainingPoints` and `msBeforeNext`.

### Inngest function (`src/inngest/functions.ts`)

`codeAgentFunction`, id `code-agent`, triggered by event **`code-agent/run`** with data `{ value: string, projectId: string }`. Steps:

1. **`get-sandbox-id`** — `Sandbox.create("vibe-nextjs-00001")`, `setTimeout(SANDBOX_TIMEOUT)` (30 min); returns `sandboxId`.
2. **`get-previous-messages`** — loads all `Message` rows for the project (`createdAt asc`), maps `USER→user` / `ASSISTANT→assistant` into agent-kit `Message[]`.
3. **Agent state** — `createState<AgentState>` seeded with `{ summary: "", files: {} }` and `messages` history.
4. **`codeagent`** — `createAgent` with system prompt `PROMPT`, model `gemini({ model: "gemini-2.5-flash" })`, tools:
   - `terminal({ command })` — `sandbox.commands.run` capturing stdout/stderr; returns output or an error string.
   - `createOrUpdateFiles({ files: [{path, content}] })` — `sandbox.files.write` each file; merges into `network.state.data.files`.
   - `readFiles({ files: string[] })` — returns JSON `[{path, content}]`.
   - `lifecycle.onResponse` — if the last assistant text contains `<task_summary>`, stores it in `state.summary` (used as the loop-termination signal).
5. **Network** — `createNetwork` with `maxIter: 15`; router returns `undefined` (done) once `summary` is set, else routes back to `codeAgent`.
6. `network.run(event.data.value, { state })` executes the agent.
7. **Helper agents** — `fragmentTitleGenerator` (prompt `FRAGMENT_TITLE_PROMPT`, ≤3-word title) and `responseGenerator` (prompt `RESPONSE_PROMPT`, 1–3 sentence user-facing summary). ⚠️ The code calls `fragmentTitleGenerator.run(...)` **twice**; `responseGenerator` is never invoked (bug).
8. **`get-sandbox-url`** — `getSandbox(sandboxId).getHost(3000)` → `https://<host>`.
9. **`save-result`** — error case writes `ASSISTANT`/`ERROR` message; success writes `ASSISTANT`/`RESULT` message with nested `fragment { SandboxUrl, title, files }`.
10. Returns `{ url, title: "Fragment", files, summary }`.

Helpers in `src/inngest/utills.ts`: `getSandbox` (connect + refresh timeout), `lastAssistantTextMeassageContent` (extracts last assistant text, joining content arrays), `parseAgentOutput` (unwraps first text message).

### Error handling

- tRPC: `UNAUTHORIZED` (auth middleware), `NOT_FOUND` (ownership), `BAD_REQUEST` / `TOO_MANY_REQUESTS` (credit consumption), plus default INTERNAL_SERVER_ERROR.
- Agent: tool handlers catch exceptions and return `"Error" + e` strings so the model can self-correct; top-level failure produces an `ERROR` message row.
- UI: sonner toasts on mutation errors; `react-error-boundary` around `ProjectView` sections; global `src/app/error.tsx`.

---

## API Reference

The only HTTP API surface is two route handlers; all application data flows through **tRPC** (not REST). tRPC procedure calls are made via `GET|POST /api/trpc/<procedure.path>` (batched by `httpBatchLink`), serialized with superjson.

### HTTP routes

| Method | Endpoint | Description | Auth | Request | Response |
|---|---|---|---|---|---|
| GET, POST | `/api/trpc/[trpc]` | tRPC fetch adapter serving `appRouter` | Per-procedure (`protectedProcedure` requires Clerk session) | tRPC wire format (superjson) | tRPC JSON envelope `{ result: { data } }` or `{ error: { message, code, data } }` |
| GET, POST, PUT | `/api/inngest` | Inngest function serve endpoint (introspection, execution, sync) | Inngest signing (SDK-managed) | Inngest protocol | Inngest responses |
| * | `/sign-in/*`, `/sign-up/*` | Clerk-hosted auth UI pages | Public | — | HTML (Clerk components) |

### tRPC procedures

All procedures below are `protectedProcedure` (require `ctx.auth.userId`).

#### `projects.getOne`

- **Input:** `{ id: string }` (min 1)
- **Returns:** `Project` — `{ id, name, userId, createdAt, updatedAt, message? }` (scalar fields only; relation not included)
- **Errors:** `NOT_FOUND` "project not found"; `UNAUTHORIZED`

#### `projects.getMany`

- **Input:** none
- **Returns:** `Project[]` ordered by `updatedAt desc`

#### `projects.create`

- **Input:** `{ value: string }` (1–10000 chars)
- **Returns:** created `Project` (with nested `message` created)
- **Side effects:** consumes 1 credit; creates initial `USER`/`RESULT` message; sends `code-agent/run` Inngest event
- **Errors:** `TOO_MANY_REQUESTS` "You have run out of credits"; `BAD_REQUEST` on unexpected credit errors; `UNAUTHORIZED`

#### `messages.getMany`

- **Input:** `{ projectId: string }` (min 1)
- **Returns:** `Message[]` including `fragment` (`{ id, messageId, SandboxUrl, title, files, createdAt, updatedAt } | null`), ordered by `updatedAt asc`; scoped to caller's projects

#### `messages.create`

- **Input:** `{ value: string }` (1–10000), `{ projectId: string }` (min 1)
- **Returns:** created `Message` (`USER`/`RESULT`)
- **Side effects:** consumes 1 credit; sends `code-agent/run` with `{ value, projectId }`
- **Errors:** `NOT_FOUND` "Project not found"; `TOO_MANY_REQUESTS`; `BAD_REQUEST`; `UNAUTHORIZED`

#### `usage.status`

- **Input:** none
- **Returns:** `{ remainingPoints: number, msBeforeNext: number }`

### Inngest event contract

| Event name | Data | Emitted by | Consumed by |
|---|---|---|---|
| `code-agent/run` | `{ value: string, projectId: string }` | `projects.create`, `messages.create` | `codeAgentFunction` |

---

## Database Architecture

**PostgreSQL** via Prisma 6. Client generated to `src/generated/prisma` (`prisma-client-js` generator, gitignored).

### Schema (`prisma/schema.prisma`)

```prisma
model Project {
  id        String    @id @default(uuid())
  name      String
  userId    String              // Clerk user id (no FK — external IdP)
  createdAt DateTime  @default(now())
  updatedAt DateTime  @updatedAt
  message   Message[]
}

enum MessageRole { USER ASSISTANT }
enum MessageType { RESULT ERROR }

model Message {
  id        String      @id @default(uuid())
  content   String
  role      MessageRole
  type      MessageType
  createdAt DateTime    @default(now())
  updatedAt DateTime    @updatedAt
  projectId String
  project   Project     @relation(fields: [projectId], references: [id], onDelete: Cascade)
  fragment  Fragment?
}

model Fragment {
  id         String   @id @default(uuid())
  messageId  String   @unique
  message    Message  @relation(fields: [messageId], references: [id], onDelete: Cascade)
  SandboxUrl String
  title      String
  files      Json               // { [path]: content }
  createdAt  DateTime @default(now())
  updatedAt  DateTime @updatedAt
}

model Usage {                     // rate-limiter-flexible backing table
  key    String   @id             // = Clerk userId
  points Int
  expire DateTime?
}
```

### Relationships & constraints

- `Project 1—* Message` (FK `Message.projectId`, `ON DELETE CASCADE`).
- `Message 1—0..1 Fragment` (FK `Fragment.messageId` unique, `ON DELETE CASCADE`).
- `Project.userId` is a plain string — there is **no** `User` table; identity lives in Clerk.
- No secondary indexes beyond PKs and `Fragment.messageId` unique.

### ER diagram

```mermaid
erDiagram
    Project ||--o{ Message : "has"
    Message ||--o| Fragment : "produces"
    Project {
        string id PK
        string name
        string userId
        datetime createdAt
        datetime updatedAt
    }
    Message {
        string id PK
        string content
        enum role "USER|ASSISTANT"
        enum type "RESULT|ERROR"
        string projectId FK
        datetime createdAt
        datetime updatedAt
    }
    Fragment {
        string id PK
        string messageId FK "unique"
        string SandboxUrl
        string title
        json files
        datetime createdAt
        datetime updatedAt
    }
    Usage {
        string key PK
        int points
        datetime expire
    }
```

### Migrations (`prisma/migrations/`)

| Migration | Change |
|---|---|
| `20251010111802_message_fragment` | Creates `MessageRole`/`MessageType` enums, `Message`, `Fragment` (initially with `file` JSONB column) |
| `20251010124055_add_files_column` | Drops `Fragment.file`, adds `Fragment.files` JSONB |
| `20251012081515_projects` | Adds `Message.projectId`, creates `Project`, FK cascade |
| `20251017175100_user_id` | Adds required `Project.userId` |
| `20251017193352_usage` | Creates `Usage` table for the rate limiter |

No seed script exists. Apply with `npx prisma migrate dev` (dev) / `npx prisma migrate deploy` (prod); generate the client via `npm run postinstall` (`prisma generate`).

### Data lifecycle

- **Write path**: tRPC mutations insert user/project/message rows synchronously; the Inngest function later inserts the assistant `Message` + `Fragment` (or an `ERROR` message). `Usage` rows are upserted by `rate-limiter-flexible` on each credit-consuming call.
- **Read path**: `messages.getMany` includes `fragment`; project page prefetches on the server and polls every 5 s.
- **Deletion**: cascade deletes handle project/message/fragment cleanup, but no UI or API exposes deletion.

---

## Authentication & Authorization

- **Provider**: Clerk (`@clerk/nextjs` v6). `ClerkProvider` wraps the app in `src/app/layout.tsx` with `colorPrimary: #1E3A8A`.
- **Route protection**: `src/middleware.ts` — `clerkMiddleware` + `createRouteMatcher`. Public: `/`, `/sign-in(.*)`, `/sign-up(.*)`, `/api(.*)`, `/pricing(.*)`. Everything else → `auth.protect()` (redirects to sign-in). Matcher skips Next internals/static assets but always runs for `/api` and `/trpc`.
- **API protection**: independent second layer — `isAuthed` tRPC middleware rejects requests without `ctx.auth.userId` with `UNAUTHORIZED`. Note `/api(.*)` is public at the middleware level, so tRPC authorization relies entirely on this procedure-level check.
- **Ownership checks**: every query/mutation scopes by `userId` (`projects.getOne/getMany/create`, `messages.getMany/create` via `project.userId` relation filter), preventing cross-user access.
- **Plans/billing**: Clerk "pro" plan detected via `has({ plan: "pro" })` (`src/lib/usage.ts`, `project-view.tsx`, `usage.tsx`); pricing page renders Clerk's `PricingTable`. Pro raises the credit quota from 2 to 100 per 30 days.
- **Sessions/tokens**: managed entirely by Clerk (cookie-based session); no custom token handling in the codebase.
- **Password handling**: delegated to Clerk; no passwords are stored or processed locally.

---

## External Integrations

| Service | Purpose | Method | Credentials required | Data exchanged | Failure handling |
|---|---|---|---|---|---|
| **Clerk** | Authentication, user profiles, plan gating, pricing table | `@clerk/nextjs` SDK + middleware | `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY` | Session claims (`userId`, `has({plan})`), user metadata | Unauthenticated tRPC calls → `UNAUTHORIZED`; UI opens sign-in modal or redirects to `/pricing` |
| **PostgreSQL** | Primary datastore | Prisma 6 (`DATABASE_URL`) | `DATABASE_URL` | Projects, messages, fragments, usage counters | Prisma errors propagate as tRPC `INTERNAL_SERVER_ERROR` |
| **Inngest** | Durable execution of the code-agent function | `inngest` SDK; events via `inngest.send`; functions served at `/api/inngest` | `INNGEST_EVENT_KEY`, `INNGEST_SIGNING_KEY` (inference — see Env vars) | `code-agent/run` events `{value, projectId}`; step outputs | Inngest retries failed steps; agent-level failures become `ERROR` messages |
| **E2B** | Sandboxed Next.js dev environments | `@e2b/code-interpreter` SDK (`Sandbox.create/connect`, `commands.run`, `files.*`, `getHost`) | `E2B_API_KEY` (SDK-inferred) | File contents, shell commands, public preview URL | Tool errors returned to the model as strings; missing summary/files → `ERROR` message |
| **Google Gemini** | LLM for code agent + title/response generators | `@inngest/agent-kit` `gemini({ model: "gemini-2.5-flash" })` | Gemini API key (SDK-inferred env var — see Env vars) | Prompts + conversation history → generated files/text | Model/agent failure → no summary → `ERROR` message |

**E2B template** (`sandbox-tempelates/nextjs/`): template name `vibe-nextjs-00001` (id `9m9qt604lcyu7ypfajgo`, team `d3a04693-…` in `e2b.toml`). Dockerfile builds `node:21-slim`, scaffolds `create-next-app@15.3.3`, runs `shadcn@2.6.3 init -b neutral` + `shadcn add --all`, moves the app to `/home/user`. `compile_page.sh` (the template start command) launches `npx next dev --turbopack` in `/home/user` after pinging port 3000. The agent prompt (`src/prompt.ts`) encodes this environment contract: Shadcn components pre-installed under `@/components/ui/*`, `cn` from `@/lib/utils`, relative file paths only, no `npm run dev/build` (server already running), no CSS files, must end with `<task_summary>`.

---

## Environment Variables

Only two variables are referenced directly in source; the rest are required by SDKs (marked *inferred*). There is **no `.env.example`** in the repo.

| Variable | Purpose | Required | Default | Used By |
|---|---|---|---|---|
| `DATABASE_URL` | PostgreSQL connection string for Prisma | Yes | — | `prisma/schema.prisma` |
| `NEXT_PUBLIC_APP_URL` | Base URL prepended to `/api/trpc` for server-side tRPC calls (client uses relative URL) | Recommended in prod | `''` (falls back to relative) | `src/trpc/client.tsx` |
| `NODE_ENV` | Gates Prisma global-singleton caching | Set by Next.js | — | `src/lib/db.ts` |
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | Clerk browser key | Yes | — | `@clerk/nextjs` (*inferred*) |
| `CLERK_SECRET_KEY` | Clerk server key | Yes | — | `@clerk/nextjs` server/middleware (*inferred*) |
| `NEXT_PUBLIC_CLERK_SIGN_IN_URL` | Custom sign-in path | No | `/sign-in` | Clerk middleware/pages (*inferred*) |
| `NEXT_PUBLIC_CLERK_SIGN_UP_URL` | Custom sign-up path | No | `/sign-up` | Clerk middleware/pages (*inferred*) |
| `INNGEST_EVENT_KEY` | Send events to Inngest Cloud | Yes (prod) | — | `inngest` client (`inngest.send`) (*inferred*) |
| `INNGEST_SIGNING_KEY` | Verify/serve Inngest functions | Yes (prod) | — | `/api/inngest` serve (*inferred*) |
| `INNGEST_DEV` / `INNGEST_BASE_URL` | Point SDK at local Inngest dev server | Dev only | — | `inngest` SDK (*inferred*) |
| `E2B_API_KEY` | Authenticate E2B sandbox API | Yes | — | `@e2b/code-interpreter` (*inferred*) |
| `GOOGLE_GENERATIVE_AI_API_KEY` (or equivalent Gemini key env) | Authenticate Gemini model calls in agent-kit | Yes | — | `@inngest/agent-kit` → AI SDK Google provider (*inferred — verify exact name against installed agent-kit version*) |

> ⚠️ Verify the exact Gemini env var name for your `@inngest/agent-kit@^0.13.0` install; the codebase never references it explicitly.

---

## Installation & Local Development

### Prerequisites

- Node.js (developed against Next.js 15 / React 19; Node 20+ recommended)
- npm (project uses `package-lock.json`)
- PostgreSQL database
- Accounts/keys for: Clerk, Inngest, E2B, Google Gemini

### Steps

```bash
# 1. Clone and install (postinstall runs `prisma generate`)
git clone <repo-url> && cd vibe
npm install

# 2. Configure environment — create .env.local (all .env* are gitignored)
#    DATABASE_URL, Clerk keys, Inngest keys, E2B_API_KEY, Gemini key,
#    NEXT_PUBLIC_APP_URL=http://localhost:3000

# 3. Set up the database
npx prisma migrate dev        # applies migrations in prisma/migrations
# or: npx prisma migrate deploy && npx prisma generate

# 4. Start Inngest dev server (separate terminal) so events/functions run locally
npx inngest-cli dev           # exposes the dev server; point SDK via INNGEST_DEV=1

# 5. Run the app
npm run dev                   # next dev --turbopack → http://localhost:3000
```

The E2B template `vibe-nextjs-00001` must already exist in your E2B account (it is defined by `sandbox-tempelates/nextjs/e2b.toml`; rebuild it with the E2B CLI if needed). Sandboxes are created by name, so the template must be deployed to the same E2B team that `E2B_API_KEY` belongs to.

---

## Available Scripts & Commands

From `package.json`:

| Command | Does |
|---|---|
| `npm run dev` | `next dev --turbopack` — development server with Turbopack |
| `npm run build` | `next build` — production build |
| `npm run start` | `next start` — serve the production build |
| `npm run lint` | `next lint` — Next.js linting (note: `next lint` was removed in Next 15; this script may not work — see Limitations) |
| `npm run postinstall` | `prisma generate` — regenerates the Prisma client into `src/generated/prisma` |

Prisma CLI commands used in this project: `npx prisma migrate dev`, `npx prisma migrate deploy`, `npx prisma generate`, `npx prisma studio` (all standard Prisma 6 commands).

Inngest: `npx inngest-cli dev` runs the local Inngest dev server for event/function testing.

---

## Testing Strategy

**There is no test infrastructure.** The repository contains:

- No test files, no test runner (no Jest/Vitest/Playwright deps).
- No CI configuration (`.github/` absent).
- No coverage or mocking setup.

Verification is manual: run `npm run dev`, exercise the flows (sign up → create project → wait for agent → preview/code tabs → send follow-up → check credits). `npm run build` is the only automated correctness gate available.

---

## Deployment & Production

### What exists

- Standard Next.js build/start (`npm run build && npm run start`); no `vercel.json`, Dockerfile, or deploy scripts for the app itself.
- `next.config.ts` is empty — no custom headers, redirects, or image config.
- Prisma migrations are production-ready (`migrate deploy`); the client is generated at install time.

### Requirements for production

1. **PostgreSQL** reachable via `DATABASE_URL`; run `prisma migrate deploy`.
2. **Inngest**: point `INNGEST_EVENT_KEY`/`INNGEST_SIGNING_KEY` at Inngest Cloud (or self-hosted) and ensure `/api/inngest` is reachable by Inngest's servers (the app appears oriented toward Vercel + Inngest Cloud, per the leftover create-next-app README).
3. **Clerk** production instance keys; configure authorized domains/redirect URLs in the Clerk dashboard.
4. **E2B**: `E2B_API_KEY` for the team owning template `vibe-nextjs-00001`.
5. **Gemini** API key for the agent model.
6. **`NEXT_PUBLIC_APP_URL`** set to the deployed origin so server-side tRPC calls resolve correctly.

### Runtime characteristics

- Long-running work is offloaded to Inngest functions (up to ~30 min sandbox lifetime), so the Next.js process only handles requests/mutations — suitable for serverless, subject to Inngest function duration limits.
- No health-check endpoint, structured logging, metrics, or error-tracking integration exists. `console.error` is used sparingly (agent command failures, usage duration formatting).
- Prisma client is a singleton in production (`NODE_ENV === 'production'` skips the `globalThis` cache write but still reuses the module-level instance per process).

### Recommendations (not implemented)

- Add `/api/health` for load-balancer probes.
- Add structured logging/observability (e.g., Sentry) around tRPC errors and Inngest failures.
- Make the Inngest client ID (`"vibe-development"`) and E2B template name environment-configurable.
- Add CSP/security headers in `next.config.ts`.

---

## Error Handling & Observability

- **tRPC errors**: typed `TRPCError`s — `UNAUTHORIZED`, `NOT_FOUND`, `BAD_REQUEST`, `TOO_MANY_REQUESTS`; everything else surfaces as `INTERNAL_SERVER_ERROR` with superjson-serialized details.
- **Agent errors**: tool handlers never throw to the runtime — they return `"Error…"` strings (with stdout/stderr for terminal failures) so the model can react; catastrophic failure (no summary/files) persists an `ERROR`-type `Message` rendered in red.
- **UI errors**: `react-error-boundary` around `ProjectHeader`/`MessagesContainer` in `ProjectView` and the project page; global `src/app/error.tsx` (minimal "Global error" fallback); sonner toasts for mutation failures.
- **Logging**: minimal — `console.error` in `functions.ts` (failed sandbox commands) and `usage.tsx` (duration formatting). No request logging, log levels, or aggregation.
- **Monitoring**: none configured.

---

## Security Considerations

**Positive**

- Two-layer auth: Clerk middleware protects pages; tRPC `protectedProcedure` independently enforces auth on every procedure.
- Ownership scoping on all data access (`userId` filters / relation filters).
- Input validation via zod on every procedure input.
- Secrets kept in env vars; `.gitignore` excludes `.env*`; no credentials found in source.
- Generated apps run in E2B microVM sandboxes, not on the app server; preview iframe uses a restrictive `sandbox` attribute (`allow-forms allow-scripts allow-same-origin` — note `allow-same-origin` + `allow-scripts` together can allow sandbox escape in some contexts; the content is AI-generated and semi-trusted).
- Rate limiting on credit-consuming mutations via `rate-limiter-flexible` + Postgres.

**Concerns / limitations**

- `/api(.*)` is public at the middleware level — protection relies solely on per-procedure auth (acceptable here since all procedures are protected, but fragile if a public procedure is added later).
- `userId` on `Project` is an unverified string; correctness depends on `ctx.auth.userId` always being the Clerk ID.
- AI agent file paths/content are not validated — a prompt-injected or misbehaving model could write arbitrary paths inside the sandbox (contained by E2B, but the generated app itself is untrusted code served to the user's browser).
- Client form limit (1000 chars) is stricter than server (10000) — inconsistent but not a vulnerability.
- No CSP headers, no explicit CSRF tokens (relies on Clerk + SameSite cookies), no request signing on the tRPC endpoint beyond Clerk session.
- Credit check and message/project creation are **not transactional** — a failure between `consumeCredits()` and `create` could charge without creating (or vice versa); `consumeCredits` runs before the insert.
- Rate limiting is per-user only; no IP-based throttling on auth or API routes.
- `sandbox-tempelates/nextjs/e2b.toml` contains a real-looking E2B `team_id` and template id committed to the repo (identifiers, not secrets, but should be reviewed).
- `code-view`/`file-explorer` render AI-generated code as text via Prism — no `dangerouslySetInnerHTML` of file content; safe. (`components/ui/chart.tsx`, a stock shadcn file, uses `dangerouslySetInnerHTML` for CSS config only.)

---

## Known Limitations & Future Improvements

### Existing limitations (verified in code)

1. **Bug — response generator never runs**: `src/inngest/functions.ts` calls `fragmentTitleGenerator.run(result.state.data.summary)` twice; `responseGenerator` (built with `RESPONSE_PROMPT`) is unused, so assistant message text is produced by the title prompt.
2. **No file persistence across runs**: each `code-agent/run` creates a **new** sandbox and resets `files: {}`; follow-up prompts rebuild from message history only — prior generated files are not carried into the new sandbox (the prompt history includes text, not file contents).
3. **Polling, not realtime**: 5 s `refetchInterval` on `messages.getMany`.
4. **No project/message/fragment deletion** anywhere in UI or API.
5. **No tests, CI, lint config enforcement, or seed data.** `npm run lint` invokes `next lint`, which was removed in Next.js 15 — likely broken.
6. **Hardcoded identifiers**: Inngest client id `"vibe-development"`, E2B template `"vibe-nextjs-00001"`, E2B `team_id` in `e2b.toml`.
7. **No `.env.example`** and no startup env validation.
8. **Client/server validation mismatch**: forms cap input at 1000 chars; procedures allow 10000.
9. **Unused imports/dead code** in several files (e.g., `domain`, `stream/consumers`, assorted radix/zod imports in forms).
10. **Global error page is a stub** ("Global error"); `error.tsx` doesn't log or offer recovery.
11. **Sandbox cost/cleanup**: sandboxes rely on the 30-minute E2B timeout; there is no explicit kill step after the run.
12. **`getUsageStatus().remainingPoints`** defaults to `0` when no `Usage` row exists (first-time users may see 0 until the limiter initializes state — depends on `rate-limiter-flexible` semantics).

### Potential improvements (proposed, not implemented)

- Persist/restore sandbox filesystem (or reuse sandboxes per project) so follow-ups edit the same app.
- Replace polling with Inngest Realtime or SSE.
- Add project rename/delete, message regeneration, and fragment versioning.
- Add tests (unit for routers/usage, integration for agent function with mocked E2B/Gemini), CI, and a `.env.example`.
- Transactional credit consumption + message creation; idempotency keys on `inngest.send`.
- Environment-driven config for Inngest id, E2B template, and model name.
- Structured logging + error tracking; health endpoint; CSP headers.

---

## Troubleshooting

| Symptom | Likely cause / fix |
|---|---|
| `prisma generate` fails on install | `DATABASE_URL` missing/invalid, or Postgres unreachable; ensure `.env*` is loaded and DB is running |
| Sign-in redirects loop | Clerk keys missing/mismatched; verify `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` + `CLERK_SECRET_KEY` and authorized domains in Clerk dashboard |
| `UNAUTHORIZED` on every tRPC call | Not signed in, or `isAuthed` middleware failing — check Clerk session cookie and middleware matcher |
| "You have run out of credits" immediately | Free tier = 2 credits / 30 days; check `Usage` table row for your `userId`; upgrade to pro plan (100 credits) via `/pricing` |
| Project created but no assistant reply | Inngest dev server not running (`npx inngest-cli dev`) or `/api/inngest` unreachable; check Inngest dashboard/CLI logs for `code-agent/run` failures |
| Agent fails instantly | Missing/incorrect Gemini API key, or E2B template `vibe-nextjs-00001` not deployed to your E2B team; check function logs for `Sandbox.create` errors |
| Preview iframe blank | Sandbox timed out (30 min) or dev server crashed; check `Fragment.SandboxUrl` and open it directly; regenerate via a new message |
| `npm run lint` errors "Invalid project directory" / command not found | `next lint` removed in Next 15 — use `npx eslint` with a flat config or upgrade tooling |
| Type errors for `@/generated/prisma` | Run `npx prisma generate` (or `npm install` to trigger `postinstall`) |
| tRPC calls fail during SSR | Set `NEXT_PUBLIC_APP_URL` to the absolute origin in production |

---

## Contribution Guidelines

No explicit contribution policy, branching convention, or PR template exists in the repo. Reasonable defaults consistent with the codebase:

- **Style**: TypeScript strict mode; `"@/*"` → `./src/*` imports; feature code organized under `src/modules/<domain>/{server,ui}`; shadcn/ui components for UI primitives; Tailwind for styling; zod for input validation.
- **Workflow**: `npm run dev` for development; `npm run build` to verify production build (there is no working lint/test gate — add checks before relying on them).
- **DB changes**: edit `prisma/schema.prisma`, run `npx prisma migrate dev --name <change>`, commit the generated migration.
- **Agent changes**: prompts live in `src/prompt.ts`; agent tools/network in `src/inngest/functions.ts`; sandbox contract in `sandbox-tempelates/nextjs/`.
- **PR expectations** (inferred): keep `protectedProcedure` for user-data procedures, scope all queries by `ctx.auth.userId`, and avoid committing `.env*` files or generated Prisma client (`/src/generated/prisma` is gitignored).

---

## License

**No license file was found** in the repository (no `LICENSE`, `LICENCE`, or license field beyond `"private": true` in `package.json`). The code is unpublished/private; all rights reserved by default unless otherwise granted by the copyright holder.
