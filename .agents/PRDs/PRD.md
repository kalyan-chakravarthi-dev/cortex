# PRD: Cortex Migration — Next.js → Vite + React Router v6 + FastAPI

> **Status:** Ready for implementation planning
> **Last updated:** 2026-05-21
> **Source of truth:** `Cortex — Architecture & Migration Reference` (all §13 decisions locked)

---

## 1. Executive Summary

Cortex is a spaced-repetition "DSA practice OS." Users move through **courses → stages → sessions** (lessons/problems). Completing or reviewing a session emits **domain events** that drive an SM2 spaced-repetition schedule, an activity heatmap, weekly targets, and cognitive (effort/frustration) metrics. State is **event-sourced on the client** (Zustand) and synced to the server through a resilient, offline-tolerant event queue.

This PRD covers a **stack migration**, not a feature build. Cortex currently runs on **Next.js 14 (App Router, RSC)** with **Drizzle ORM**, **Server Actions**, and **`@supabase/ssr`** cookie-based auth. We are migrating to a clean separation: a **Vite + React 18 SPA** (React Router v6 data router) on the frontend and a **FastAPI (Python)** REST service backed by **SQLModel + Alembic** on the same PostgreSQL (Supabase-hosted) database. Auth moves to the client-side `@supabase/supabase-js` SDK with JWT bearer tokens verified by FastAPI.

The core value of the migration is **architectural clarity and portability**: the framework-agnostic heart of the app — Zustand stores, the event bus, the SM2 algorithm, types, components, and the Tailwind/token system — ports **verbatim**, while the Next.js-specific shell (App Router, Server Actions, middleware, Supabase-SSR glue) is rewritten against well-understood REST + client-side routing primitives. **MVP goal:** reach full behavioral parity with today's app on the new stack, with the dual-write event sync collapsed to a single `POST /events/batch` endpoint, zero regressions in the existing Vitest/Playwright suites, and a clean client/server boundary that is easier to reason about and extend.

---

## 2. Mission

**Mission:** Give serious DSA learners a focused, low-friction practice environment that schedules the *right* problem at the *right* time, tracks effort honestly, and never loses their work — even offline.

The migration's mission is narrower: **preserve every user-visible behavior while replacing the runtime foundation with a simpler, more portable, clearly layered architecture.**

**Core principles**
1. **Behavioral parity first.** No user-facing feature changes during the migration. If a behavior changes, it is a bug.
2. **Lift the agnostic core verbatim.** Stores, event bus, SM2, types, and design tokens move untouched. Rewrites are confined to the framework boundary.
3. **One source of truth for sync.** Collapse the dual-write (Server Action + REST) into a single, idempotent `POST /events/batch`. The server owns all persistence.
4. **Trust the token, never the payload.** `user_id` for every persisted event is derived from the verified Supabase JWT — never read from a request body.
5. **Offline tolerance is non-negotiable.** The event queue, exponential backoff, and localStorage persistence survive the migration unchanged.

---

## 3. Target Users

### Persona A — The DSA Learner (end user, behavior to preserve)
- **Who:** University students and early-career engineers grinding interview prep / DSA mastery.
- **Technical comfort:** High. Comfortable with code editors, keyboard shortcuts, markdown.
- **Needs:** A schedule that tells them what to review today; a sense of progress (heatmap, mastery, weekly target); the ability to capture links and notes mid-session; resilience when their connection drops.
- **Pain points (must not regress):** Losing in-progress timer/session state; duplicate or lost events; a review queue that surfaces the wrong items; janky theme/focus-mode behavior.

### Persona B — The Migrating Engineer (primary stakeholder for this PRD)
- **Who:** The developer(s) executing the migration.
- **Technical comfort:** Expert. Full-stack TypeScript + Python.
- **Needs:** A clear map of what ports as-is vs. what gets rewritten; a locked set of decisions so no re-litigation mid-flight; a contract (the MSW handlers) to reimplement faithfully in FastAPI; green test suites as the parity gate.
- **Pain points:** Hidden Next.js coupling discovered late; ambiguity about which events persist; auth model drift between client and server.

---

## 4. MVP Scope

### In Scope

**Core Functionality (behavioral parity)**
- [ ] All 10 routes working under React Router v6 (`/`, `/problems`, `/session/:id`, `/revision/:topicId`, `/review`, `/analytics`, `/bookmarks`, `/login`, protected layout, root)
- [ ] All 5 Zustand stores ported and functioning identically (timer, progress, activity, cognitive, system) + the event queue store with one edit
- [ ] Event bus, SM2 algorithm, date utils, celebration bus, bootstrap — ported verbatim
- [ ] Session timer state machine with cold-start rehydration and auto-complete-at-zero
- [ ] SM2 spaced-repetition scheduling with 24h review-queue window
- [ ] Activity heatmap (client-only), weekly target ring, mastery tracking
- [ ] Cognitive metrics (vibe check) capture and persistence
- [ ] Link capture / bookmarks inbox
- [ ] Light/dark theme + focus mode

**Technical (the migration itself)**
- [ ] Vite + React 18 SPA scaffold (`index.html`, `main.tsx`, `vite.config.ts`)
- [ ] React Router v6 data-router with loaders feeding off `api.ts`
- [ ] Rewrite of Next.js-specific files: App Router shell, Server Actions, `middleware.ts`, Supabase-SSR glue
- [ ] Theme system replacing `next-themes` (data-theme + localStorage context)
- [ ] All `next/*` imports replaced (navigation, link, font, headers, server-only)

**Backend (FastAPI)**
- [ ] FastAPI service implementing the MSW contract (§10)
- [ ] SQLModel models for all 9 tables + Alembic migration (port of `0000_*`)
- [ ] `POST /events/batch` as the single sync endpoint persisting the 4 critical events
- [ ] JWT verification dependency (`get_current_user`) deriving `user_id` from token
- [ ] Python port of `sm2.ts` → `sm2.py`

**Integration & Deployment**
- [ ] Client-side Supabase auth (`signInWithPassword`, `persistSession`) + RR loader route guard
- [ ] MSW retained for dev/test; FastAPI for real backend
- [ ] Vitest suite green (stores, lib, mocks)
- [ ] Playwright E2E green (cross-tab broadcast, baseURL → `:5173`)
- [ ] Env split: `VITE_*` (frontend), `DATABASE_URL` + `SUPABASE_JWT_SECRET` (backend)

### Out of Scope

- [ ] **New end-user features** — this is parity-only; no new screens or behaviors
- [ ] **Heatmap server persistence** — stays client-only (decision #3)
- [ ] **Graph/knowledge-network feature** — `vis-network` removed entirely (decision #9)
- [ ] **TanStack Query or any new data-fetching layer** — RR v6 loaders + thin `api.ts` only
- [ ] **Server-side rendering / RSC** — target is a pure CSR SPA
- [ ] **FastAPI `/login` endpoint** — auth stays on the Supabase client SDK; FastAPI only verifies JWTs
- [ ] **Database engine change** — stays PostgreSQL on Supabase; only the ORM layer changes
- [ ] **FK on `user_progress.session_id`** — intentionally omitted to support legacy MSW IDs (e.g. `"two-sum"`)
- [ ] **Persisting client-only events** — events 1–3, 5–8, 10–11 never touch the DB

---

## 5. User Stories

### End-user stories (behavior to preserve)

1. **As a DSA learner, I want to start a timed session for a problem, so that I can focus and track time-on-task.**
   *Example:* I open `/session/two-sum`, hit start; the timer runs, persists across a page refresh, and auto-completes if it reaches zero.

2. **As a learner, I want the app to tell me what to review today, so that I don't have to plan my own spaced repetition.**
   *Example:* My `/review` queue shows only items whose `next_review_at` is within the next **24 hours**, ordered for review.

3. **As a learner, I want to rate my effort and frustration after a session, so that the app captures how hard it actually felt.**
   *Example:* On completion a vibe-check modal asks mental effort (1–5) and frustration (1–5); submitting persists a `SESSION_VIBE_CHECK_SUBMITTED` event to `cognitive_metrics`.

4. **As a learner, I want to capture a useful link mid-session, so that I can revisit resources later.**
   *Example:* I paste a URL into Quick Add; it appears in `/bookmarks` (inbox) and is persisted via `LINK_CAPTURED`.

5. **As a learner, I want my progress to be visible, so that I stay motivated.**
   *Example:* The dashboard shows an activity heatmap, a weekly-target ring, mastered-topic counts, and total hours/solved.

6. **As a learner working offline, I want my actions to sync when I reconnect, so that I never lose work.**
   *Example:* Events queue in localStorage with exponential backoff (1s→30s); on reconnect they flush via `POST /events/batch` exactly once each (idempotent).

7. **As a learner, I want to switch theme and toggle focus mode, so that the UI fits my environment.**
   *Example:* Dark mode persists across reloads (now via localStorage, not cookies); focus mode syncs to the DOM.

### Technical / migration stories

8. **As the migrating engineer, I want the agnostic core to compile and pass tests unchanged, so that I can trust the lift-and-shift.**
   *Example:* `src/stores`, `src/lib` (non-server), `src/types`, `src/hooks`, `src/components` copy over and the Vitest suite is green with only the `useEventQueueStore` edit and `api.ts` base-URL change.

9. **As the engineer, I want a single idempotent sync endpoint, so that there is exactly one path for persistence.**
   *Example:* `flush()` posts ready events to `POST /events/batch`; FastAPI dedupes via `processed_events` and persists only the 4 critical event types.

10. **As the engineer, I want auth verified independently on the server, so that the client can't spoof identity.**
    *Example:* Every protected FastAPI route extracts the Bearer token, verifies the Supabase JWT, and derives `user_id` from claims — ignoring any `user_id` in the payload.

---

## 6. Core Architecture & Patterns

### High-level approach
Split the monolithic Next.js app into two clearly bounded artifacts:
- **`cortex-web/`** — a Vite + React 18 CSR SPA. Routing via React Router v6 *data router*; data loaded in route **loaders** through the existing thin `api.ts` wrapper; state in Zustand (unchanged).
- **`cortex-api/`** — a FastAPI service exposing REST endpoints, backed by SQLModel + Alembic on the existing Supabase PostgreSQL. Owns *all* persistence and JWT verification.

```
cortex-web/                               cortex-api/
├── index.html                            ├── app/
├── vite.config.ts                        │   ├── main.py          # FastAPI app, CORS, routers
├── src/                                  │   ├── deps.py          # get_current_user (JWT verify)
│   ├── main.tsx                          │   ├── db.py            # SQLModel engine + session
│   ├── router.tsx       # RR v6 routes   │   ├── models.py        # 9 SQLModel tables
│   ├── routes/          # page comps     │   ├── schemas.py       # Pydantic request/response
│   ├── loaders/         # RR loaders     │   ├── sm2.py           # port of lib/sm2.ts
│   ├── components/ ◄── copied as-is      │   └── routers/
│   ├── stores/     ◄── copied (1 edit)   │       ├── events.py    # /events, /events/batch
│   ├── lib/        ◄── api/bus/sm2/…     │       ├── courses.py
│   ├── types/      ◄── events.ts         │       ├── users.py
│   ├── hooks/      ◄── (useBlocker→RR)   │       ├── review.py
│   ├── mocks/      ◄── MSW kept          │       ├── bookmarks.py
│   └── index.css   ◄── globals.css moved │       └── metrics.py
└── package.json                          ├── alembic/  ├── alembic.ini  ├── pyproject.toml
```

### Key design patterns
- **Client-side event sourcing.** `SessionEvent` (13-variant discriminated union) is dispatched through `event-bus.ts` (`dispatchSessionEvent`, `makeEvent`, `registerEventHandler`, `initEventBus`), with a 5-min TTL idempotency map and cross-tab fan-out via BroadcastChannel.
- **Resilient sync queue.** `useEventQueueStore` holds `pending`, `retryCount`, `nextAttemptAt`, `surfacedFailure`; flushes ready events with exponential backoff; persists to localStorage key `cortex-event-queue`.
- **Loader-driven data fetching.** Replace RSC `await db…` and the custom `useFetch` with RR v6 route loaders calling `api.get<T>()`, consumed via `useLoaderData()`.
- **Protected layout route.** `middleware.ts` becomes a RR v6 layout-route `loader` (`requireAuth`) that checks `supabase.auth.getSession()` and `throw redirect("/login")` when absent.
- **Token-derived identity.** FastAPI `deps.get_current_user` verifies the Supabase JWT and yields `user_id`; routers never trust a body-supplied user id.
- **Theme as context.** Replace `next-themes` with a small `data-theme` + localStorage context provider.

### React Router skeleton (target)
```typescript
createBrowserRouter([
  { path: "/login", element: <Login /> },
  {
    element: <ProtectedLayout />,
    loader: requireAuth, // supabase.auth.getSession() → redirect if none
    children: [
      { path: "/",                  element: <Dashboard />, loader: dashboardLoader },
      { path: "/problems",          element: <Problems />,  loader: problemsLoader },
      { path: "/session/:id",       element: <Session />,   loader: sessionLoader },
      { path: "/revision/:topicId", element: <Revision />,  loader: revisionLoader },
      { path: "/review",            element: <Review /> },
      { path: "/analytics",         element: <Analytics /> },
      { path: "/bookmarks",         element: <Bookmarks />, loader: bookmarksLoader },
    ],
  },
])
```

---

## 7. Tools / Features

### Frontend feature breakdown

| Feature | Source modules | Migration action |
|---------|----------------|------------------|
| **Session timer** | `useTimerStore` | Copy verbatim; state machine + rehydration unchanged |
| **Progress & mastery** | `useProgressStore` | Copy verbatim; mastery = 3 clean sessions/topic |
| **Activity heatmap** | `useActivityStore` | Copy verbatim; **client-only**, not server-persisted |
| **Cognitive metrics** | `useCognitiveStore` | Copy verbatim; counts `FOCUS_LOST` |
| **System state** | `useSystemStore` | Copy verbatim; serverTimeOffset/online/focusMode |
| **Event sync queue** | `useEventQueueStore` | **One edit:** remove `syncEventsAction` import + second write |
| **Event bus / SM2 / dates** | `lib/event-bus.ts`, `lib/sm2.ts`, `lib/date.ts` | Copy verbatim (SM2 also ported to Python) |
| **Navigation shell** | `shell/Sidebar.tsx` | **Rewrite** nav: `next/link`→`<NavLink>`, `usePathname`→`useLocation`, `useRouter().push`→`useNavigate` |
| **App shell & dashboard** | `shell/*`, `dashboard/*` (8 comps) | Drop `"use client"`; keep |
| **Theme** | `theme-provider`, `theme-cookie-sync` | **Replace** `next-themes`; cookie→localStorage |

### Backend (FastAPI) responsibilities
- **`/events/batch`** — validate → dedupe (`processed_events`) → persist the **4 critical events** only:
  - `SESSION_COMPLETED` → reads `sessions.difficulty`, upserts `user_progress`
  - `LINK_CAPTURED` → inserts `captured_content`
  - `SM2_REVIEW_COMPLETED` → upserts `user_progress` (EF, interval, repCount, nextReviewAt)
  - `SESSION_VIBE_CHECK_SUBMITTED` → inserts `cognitive_metrics`
- **SM2 engine (`sm2.py`)** — port of `sm2.ts`: `suggest_tier`, `calculate_sm2`; EF floor 1.3; intervals n0→1d, n1→6d; `quality < 3` resets; `recent_qualities` capped at 10.
- **JWT guard (`deps.py`)** — `get_current_user` verifies Supabase JWT (JWKS / shared secret), yields `user_id` from claims.

---

## 8. Technology Stack

### Frontend (`cortex-web/`)
- **Vite** + `@vitejs/plugin-react`, **React 18**, **react-router-dom@6**
- **Zustand** (state — unchanged), **Zod** (validation — unchanged)
- **Tailwind CSS 3** + shadcn/ui + CSS-var token system (carries over)
- `@supabase/supabase-js` (client auth, `persistSession: true`)
- `lucide-react`, `shiki`, `react-markdown`, `canvas-confetti`, `clsx`, `tailwind-merge`, `class-variance-authority`, `tailwindcss-animate`
- `@fontsource/inter`, `@fontsource/jetbrains-mono` (replacing `next/font/google`)
- **MSW** retained for dev/test
- **Vitest** + **@playwright/test**

### Backend (`cortex-api/`)
- **FastAPI** + **uvicorn**
- **SQLModel** + **Alembic** + `psycopg[binary]`
- **Pydantic**, **PyJWT**, `python-dotenv`, `httpx` (test client)

### Database
- **PostgreSQL** (Supabase-hosted) — unchanged engine; ORM layer swapped from Drizzle to SQLModel.

### Replaced / dropped
| Removed | Replacement / reason |
|---------|----------------------|
| `next` 14 | `vite` + `@vitejs/plugin-react` + `react-router-dom@6` |
| `next-themes` | small theme context (data-theme + localStorage) |
| `@supabase/ssr` | `@supabase/supabase-js` (SSR client dropped) |
| `drizzle-orm`, `drizzle-kit`, `postgres` | SQLModel + Alembic + psycopg (backend) |
| `eslint-config-next` | `@eslint/js` + `typescript-eslint` + `eslint-plugin-react-hooks` |
| `server-only`, `dotenv` | dropped (no server bundle; Vite has built-in env) |
| `vis-network` | removed — no graph feature planned (decision #9) |

---

## 9. Security & Configuration

### Authentication & authorization
- **Login** is client-side: `supabase.auth.signInWithPassword()` → Supabase persists the session in localStorage.
- **Route guard** is a RR v6 layout loader (`requireAuth`) calling `supabase.auth.getSession()`; redirects to `/login` if no session.
- **Server-side enforcement:** every protected FastAPI route extracts the `Authorization: Bearer <jwt>` header, verifies the Supabase JWT (JWKS / shared secret), and derives `user_id` from token claims.
- **Hard rule:** `user_id` for all persisted events comes from the **JWT token, never the event payload** (decision #6).
- FastAPI has **no `/login` endpoint** — it only verifies tokens.

### Configuration management
| Scope | Variables |
|-------|-----------|
| Frontend `.env` | `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`, `VITE_API_BASE_URL`, `VITE_MSW_CHAOS` |
| Backend `.env` | `DATABASE_URL`, `SUPABASE_JWT_SECRET` |

`api.ts` base changes from `/api` → `import.meta.env.VITE_API_BASE_URL`. `DATABASE_URL` moves backend-only.

### Security scope
- **In scope:** JWT verification on every protected endpoint; idempotency via `processed_events`; token-derived identity; httpOnly handled by Supabase client session model.
- **Out of scope:** rate limiting, RBAC beyond per-user ownership, audit logging, secret rotation tooling (post-MVP).

### Deployment considerations
- Two deployables: static SPA bundle (`cortex-web`) + FastAPI service (`cortex-api`).
- CORS configured in FastAPI `main.py` to allow the SPA origin + Authorization header.
- Playwright `baseURL` → `:5173`, `webServer` cmd → `vite`. CI migrate workflow moves to Alembic.

---

## 10. API Specification

All routes require `Authorization: Bearer <supabase_jwt>`. `user_id` is always derived from the verified token.

| Method | Path | Tables | Notes |
|--------|------|--------|-------|
| POST | `/events/batch` | processed_events, user_progress, captured_content, cognitive_metrics | **Main sync endpoint:** validate → dedupe → persist 4 event types |
| GET | `/events?since=N` | — | Event log; events with `timestamp > since` |
| GET | `/user/me` | users, user_settings | Profile + weekly target |
| GET | `/courses` | courses, stages | Full catalogue |
| GET | `/courses/{id}` | courses, stages, sessions | Single course |
| GET | `/problems?course=&stage=` | sessions | Filtered session list |
| GET | `/sessions/{id}` | sessions | 404 if missing |
| GET | `/review-queue` | user_progress ⋈ sessions | **24h window** (`next_review_at <= now()+24h`) |
| POST | `/sm2-review` | user_progress | Update SM2 state |
| GET | `/dashboard` | user_progress, sessions | Combined initial data |
| GET | `/bookmarks` | captured_content | status `inbox` or `assigned` |
| DELETE | `/bookmarks/{id}` | captured_content | 404 if missing |
| POST | `/inbox` | captured_content | Mirrors `LINK_CAPTURED` |
| GET | `/revision/{topicId}` | — | Content store; 404 if missing |
| POST | `/cognitive-metrics` | cognitive_metrics | Vibe check persistence |

### `POST /events/batch` (the queue flush target)
**Request**
```json
{ "events": [ { "id": "evt_…", "type": "SESSION_COMPLETED", "timestamp": 1716240000000, "...": "payload" } ] }
```
**Response**
```json
{ "results": [ { "id": "evt_…", "status": "ok" } ], "serverTime": 1716240000123 }
```
**Behavior:** for each event, check `processed_events`; if new and one of the 4 critical types, persist + record; client-only types acknowledged but not persisted. Idempotent — replays return `ok` without double-writing.

### Database schema (9 tables)
`courses 1─* stages 1─* sessions` · `users 1─1 user_settings` · `users 1─* user_progress` · `users 1─* cognitive_metrics` · `users 1─* captured_content` · `processed_events` (server idempotency).

> `user_progress.session_id` intentionally has **no FK** (supports legacy MSW IDs like `"two-sum"`). New tables `users` and `user_settings` added per decisions #4 and #2.

---

## 11. Success Criteria

### MVP success definition
The new stack is "done" when Cortex runs entirely on Vite + RR v6 + FastAPI with **full behavioral parity** to the Next.js app, the dual-write is collapsed to a single endpoint, and all existing tests pass.

### Functional requirements
- [ ] All 10 routes render and navigate correctly under React Router v6
- [ ] Session timer survives refresh, auto-completes at zero, and rehydrates on cold start
- [ ] Review queue surfaces exactly the items due within 24h
- [ ] The 4 critical events persist correctly; the other 9 remain client-only
- [ ] Offline → online transition flushes the queue exactly once per event (idempotent)
- [ ] Login / logout / route guard work via Supabase client SDK + RR loader
- [ ] FastAPI rejects requests with missing/invalid JWTs; `user_id` derived from token
- [ ] Theme + focus mode persist and apply (localStorage-based)

### Quality indicators
- [ ] Vitest suite green (stores, lib, mocks) with only the documented edits
- [ ] Playwright E2E green, including the cross-tab broadcast test
- [ ] No remaining `next/*` imports anywhere in `cortex-web`
- [ ] `sm2.py` produces identical outputs to `sm2.ts` for a shared test vector set
- [ ] Alembic migration reproduces the exact schema from `0000_*` (+ 2 new tables)

### User experience goals
- [ ] No perceptible behavior change for end users (a learner cannot tell the stack changed)
- [ ] No lost or duplicated events during the migration window
- [ ] Cold-start and navigation feel at least as responsive as the RSC app

---

## 12. Implementation Phases

### Phase 1 — Scaffold & Agnostic Core Lift
**Goal:** Stand up the Vite SPA and prove the framework-agnostic core runs untouched.
- [ ] Create `cortex-web/` with `index.html`, `vite.config.ts`, `src/main.tsx`, `vite-tsconfig-paths`
- [ ] Move `globals.css` → `src/index.css`; update Tailwind `content` globs; `components.json` `rsc:false`
- [ ] Copy `stores/`, `lib/` (non-server), `types/`, `hooks/`, `components/`, `mocks/` verbatim
- [ ] Apply the two required edits: `useEventQueueStore` (drop `syncEventsAction`), `api.ts` (`VITE_API_BASE_URL`)
- [ ] Replace fonts (`@fontsource/*`) and theme system (data-theme + localStorage context)
- **Validation:** Vitest store/lib/mock suites green against MSW; app boots with MSW backend.

### Phase 2 — Routing, Auth & Shell Rewrite
**Goal:** Replace all Next.js-specific shell code with RR v6 + client Supabase.
- [ ] Build `router.tsx` (data router) + `routes/` page components from App Router pages
- [ ] Implement loaders (`dashboard`, `problems`, `session`, `revision`, `bookmarks`) over `api.ts`
- [ ] Rewrite `Sidebar.tsx` navigation to RR primitives; drop `"use client"` everywhere
- [ ] Implement `requireAuth` protected layout loader + client-side `signIn`/`signUp`
- [ ] Swap `useBlocker` to RR v6 native; convert `notFound()`/`redirect()` to loader equivalents
- **Validation:** All 10 routes navigate; auth guard redirects; Playwright cross-tab test green at `:5173`.

### Phase 3 — FastAPI Backend & Real Persistence
**Goal:** Replace MSW with a real FastAPI service on the existing PostgreSQL.
- [ ] Scaffold `cortex-api/` (FastAPI, SQLModel engine, CORS, routers)
- [ ] Define 9 SQLModel tables; author Alembic migration porting `0000_*` + `users`/`user_settings`
- [ ] Implement `deps.get_current_user` (JWT verify) + all routers (§10)
- [ ] Port `sm2.ts` → `sm2.py`; implement `POST /events/batch` (validate → dedupe → persist 4 events)
- [ ] Point `VITE_API_BASE_URL` at FastAPI; keep MSW for dev/test toggle
- **Validation:** End-to-end flush persists the 4 events idempotently; `/review-queue` honors 24h; JWT rejection works.

### Phase 4 — Parity Hardening & Cutover
**Goal:** Verify zero regressions and finalize config/CI.
- [ ] Per-page data-need verification for unanalyzed pages (analytics, bookmarks, review, revision, problems, session player — decision #7)
- [ ] SM2 parity test vectors (TS vs Python) pass
- [ ] Update `.eslintrc` → generic React+TS; update `playwright.config`; CI → Alembic migrate
- [ ] Full Vitest + Playwright green; manual parity smoke of all user stories
- **Validation:** No `next/*` imports remain; all success criteria checked; sign-off on behavioral parity.

---

## 13. Future Considerations

- **Heatmap server persistence.** Currently client-only (decision #3); a future server event log would enable cross-device heatmaps.
- **Richer user profiles.** `users` is intentionally minimal (id, email, timezone, joined_at); expand post-MVP.
- **Knowledge graph.** `vis-network` was dropped (decision #9); a graph/relationship view could return as a deliberate feature.
- **Server-driven scheduling.** SM2 currently runs client-side and syncs results; could move scheduling fully server-side later.
- **API hardening.** Rate limiting, structured audit logs, and secret rotation once the migration stabilizes.
- **Optional SSR/edge.** If SEO or first-paint becomes a priority, a thin SSR layer could front the SPA without re-coupling to Next.js.

---

## 14. Risks & Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| **Hidden Next.js coupling** surfaces late (beyond `Sidebar.tsx`) | Schedule slip; rework | Audit confirms `Sidebar.tsx` is the only hard-nav dependency; grep for all `next/*` imports (§4.4) before Phase 2; CI lint-rule banning `next/*` in `cortex-web` |
| **SM2 logic drift** between `sm2.ts` and `sm2.py` | Wrong schedules; silent learner harm | Shared golden test-vector set run against both implementations; EF floor 1.3, reset rules, and caps explicitly asserted |
| **Event loss/duplication** during dual-write → single-endpoint switch | Lost progress; double writes | `processed_events` idempotency table + client 5-min TTL dedup; keep queue/backoff/localStorage unchanged; idempotent replay returns `ok` |
| **Auth model drift** (client session vs. server JWT) | Unauthorized access or false lockouts | FastAPI verifies JWT independently on every request; `user_id` always from token (decision #6); RR loader guard mirrors server expectation |
| **Schema/migration mismatch** (Drizzle → Alembic) | Data corruption; failed cutover | Alembic migration reviewed against `0000_*`; preserve intentional no-FK on `user_progress.session_id`; validate against a Supabase staging branch before prod |

---

## 15. Appendix

### Related documents
- **Cortex — Architecture & Migration Reference** (primary source; §13 locked decisions)
- MSW handlers (`src/mocks/handlers.ts`) — the de-facto API contract reimplemented in FastAPI
- Drizzle migration `drizzle/0000_remarkable_xorn.sql` — schema baseline ported to Alembic

### Locked decisions (final — from source §13)
| # | Decision |
|---|----------|
| 1 | Review-queue window = **24h** |
| 2 | Weekly target = **configurable** via new `user_settings` table |
| 3 | Heatmap = **client-only** for now |
| 4 | **Minimal `users` table** (id, email, timezone, joined_at) |
| 5 | Persist **4 critical events only**; rest client-only |
| 6 | `user_id` from **JWT token always** |
| 7 | **Verify data needs per page** when porting unanalyzed pages |
| 8 | Navigation blocker = **RR v6 native `useBlocker`** |
| 9 | `vis-network` **removed** |

### Key dependency references
- React Router v6 data router (`createBrowserRouter`, loaders, `useBlocker`, `redirect`)
- FastAPI + SQLModel + Alembic
- `@supabase/supabase-js` client auth with `persistSession`
- MSW (retained for dev/test parity)

### Target repo structure
Two repos: **`cortex-web/`** (Vite SPA) and **`cortex-api/`** (FastAPI). See §6 / §12 of source for the full layout.
