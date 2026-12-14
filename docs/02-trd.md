# GCE Success Hub — Stage 2: Technical Requirements Document (TRD)

**Status:** Draft for approval · **Version:** 1.0

---

## 1. Architecture decision

**Chosen:** a single **Next.js (App Router) + TypeScript** application with a **strictly layered server
side**, **PostgreSQL** via **Prisma**, and **server-side cookie sessions**.

Why this shape:

- One deployable, one origin → simple cookie sessions, no CORS, simple preview and hosting.
- Next.js gives server-rendered pages (fast on 3G, good SEO for public pages) and route handlers that
  form the documented HTTP API.
- VS Code portability: `node` + `postgres` only. No proprietary platform APIs, no vendor SDK in the
  critical path.
- Layering keeps presentation, business rules and data access separate even inside one repo, which is
  what the brief requires — not necessarily two processes.

**Rejected:** separate Express/Fastify API + SPA (two processes, CORS, duplicate auth plumbing — more
moving parts for the same behaviour); Laravel/Django (fine stacks, but a single TypeScript codebase
halves the context switching for one maintainer).

### Stack

| Layer | Choice | Notes |
| --- | --- | --- |
| Framework | Next.js 15 (App Router), React 19 | Server Components by default |
| Language | TypeScript, `strict: true` | No `any` in domain code |
| Styling | Tailwind CSS + design tokens in CSS variables | Tokens documented in `03-design-system.md` |
| UI primitives | Radix UI (a11y-correct dialogs, menus, tabs) | Unstyled, no design lock-in |
| Icons | `lucide-react` | Always paired with a text label |
| Data access | Prisma ORM | Migrations in `prisma/migrations` |
| Database | PostgreSQL 16 | Local via Docker Compose |
| Validation | Zod | Shared schemas, server-enforced |
| Auth | Own credentials auth + DB-backed sessions | Argon2id hashing (`@node-rs/argon2`) |
| Charts | Recharts | Dashboards only |
| Testing | Vitest (unit), Playwright (E2E) | See §9 |
| Logging | `pino` structured JSON with request IDs | No PII in logs |

---

## 2. Layered structure

```
src/
  app/                        # Presentation: routes, layouts, pages
    (public)/                 # home, subjects, past-papers, revision, resources, exam-info, help
    (auth)/                   # login, register, password reset
    (student)/account/        # student account, progress, streak, keys, ranking
    (admin)/admin/            # admin dashboard + management screens
    (consultant)/consultant/
    (director)/director/
    api/                      # HTTP route handlers (thin: parse → call service → shape response)
  components/                 # Presentational components (no data fetching, no business rules)
    ui/                       # Button, Card, Badge, Field, Table, Dialog, Progress, EmptyState…
    learning/                 # LessonViewer, QuestionCard, AssessmentRunner, ResultSummary
    dashboard/                # StatCard, TrendChart, DataTable, StatusPill
  server/
    domain/                   # Pure business rules — no I/O, fully unit-tested
      access/                 # entitlement + tier resolution
      assessment/             # scoring, pass mark, attempt limits
      engagement/             # streak, keys, weekly ranking
      progress/               # topic completion, recommendations
    services/                 # Application use-cases: orchestrates domain + repositories + audit
    repositories/             # Prisma queries only (the single place SQL/ORM lives)
    auth/                     # session create/verify, password hashing, RBAC guards
    http/                     # request parsing, error mapping, response helpers
    audit/                    # activity log writer
  lib/                        # framework-agnostic helpers (dates in Africa/Douala, formatting XAF)
prisma/
  schema.prisma
  migrations/
  seed/                       # demonstration content, clearly flagged
tests/
  unit/                       # domain rules
  e2e/                        # Playwright journeys
docs/
```

**Rule:** `app/` may import `services/`; `services/` may import `domain/` and `repositories/`;
`domain/` imports nothing from `server/`, `app/` or Prisma. This is enforced by an ESLint
`no-restricted-imports` boundary rule so it cannot silently rot.

---

## 3. Database requirements

Full model in `07-data-rules-and-threat-map.md`. Summary of entities:

`User`, `Session`, `AcademicLevel`, `Category`, `Subject`, `SubjectCategory`, `Topic`, `Lesson`,
`Resource`, `PastPaper`, `QuestionItem`, `Assessment`, `AssessmentQuestion`, `Attempt`, `AttemptAnswer`,
`TopicProgress`, `LearningKeyLedger`, `StreakRecord`, `Package`, `Entitlement`, `Payment`,
`Subscription`, `Institution`, `InstitutionMember`, `ConsultantAssignment`, `ConsultantReport`,
`SupportTicket`, `AuditLog`, `AppSetting`.

Requirements:

- UTF-8, `Africa/Douala` handling in the app layer; all timestamps stored as UTC `timestamptz`.
- Money stored as **integer minor units** (`Int` XAF, no decimals in XAF) — never floats.
- Foreign keys with explicit `onDelete` behaviour; soft delete only where content must survive
  (`Subject`, `Topic`, `User` via `archivedAt`).
- Indexes: `Attempt(userId, submittedAt)`, `TopicProgress(userId, topicId)`, `Entitlement(userId, levelId)`,
  `QuestionItem(topicId)`, `Payment(status, createdAt)`.
- Migrations are additive and forward-only; no destructive change ships without a documented backup step.

---

## 4. API requirements

Route handlers under `src/app/api/**`. Conventions:

- JSON in / JSON out; `Content-Type: application/json`.
- Errors: `{ "error": { "code": "ACCESS_DENIED", "message": "…", "requestId": "…" } }`.
- Status codes: 200/201 success, 400 validation, 401 unauthenticated, 403 unauthorised/not entitled,
  404 missing, 409 conflict, 422 rule violation, 429 rate limited, 500 unexpected.
- Pagination: `?page=1&pageSize=20` with `{ items, page, pageSize, total }`.
- Every mutating route: Zod validation → RBAC guard → service call → audit log.

### Endpoint map (v1)

| Method | Path | Role | Purpose |
| --- | --- | --- | --- |
| POST | `/api/auth/register` | public | Create student account |
| POST | `/api/auth/login` | public | Create session |
| POST | `/api/auth/logout` | any | Destroy session |
| GET | `/api/auth/session` | any | Current user + role + entitlements |
| POST | `/api/auth/password/forgot` · `/reset` | public | Reset flow |
| GET | `/api/academic/levels` | public | Levels + categories |
| GET | `/api/academic/subjects?level=&category=` | public | Subject list |
| GET | `/api/academic/subjects/:slug` | public | Subject + topic outline (locked flags per viewer) |
| GET | `/api/topics/:id` | entitled | Topic + lessons (403 if locked) |
| POST | `/api/practice/sessions` | student | Start practice set (free-tier quota enforced) |
| GET | `/api/assessments/:id` | entitled | Assessment metadata + questions (no answers) |
| POST | `/api/assessments/:id/attempts` | entitled | Submit answers → server-scored result |
| GET | `/api/attempts/:id` | owner/consultant | Result review with explanations |
| POST | `/api/hints` | student | Spend a learning key → one hint |
| GET | `/api/me/progress` | student | Topics, completion, recommendations |
| GET | `/api/me/engagement` | student | Streak, keys, weekly standing |
| GET | `/api/leaderboard?week=` | subscribed | Weekly ranking (display names only) |
| GET/POST | `/api/payments` | student/admin | Create payment intent record / list |
| POST | `/api/admin/payments/:id/confirm` | admin | Confirm or reject a payment |
| CRUD | `/api/admin/{levels,categories,subjects,topics,lessons,questions,resources,papers}` | admin | Content management |
| GET | `/api/admin/students` · `/api/admin/activity` | admin | Accounts + audit activity |
| GET | `/api/consultant/students` · `/students/:id/report` | consultant | Assigned students, reports |
| POST | `/api/consultant/reports` | consultant | Author a recommendation report |
| GET | `/api/director/overview` | director | Aggregated metrics |
| POST | `/api/support/tickets` | any | Contact form |
| GET | `/api/health` | public | Liveness + DB check (no data) |

OpenAPI description is generated into `docs/api.md` at implementation time and kept in sync in the PR
that changes a route.

---

## 5. Authentication and session design

- **Credentials:** email + password. Email verified by a token link (dev mode logs the link).
- **Hashing:** Argon2id, `memoryCost` 19456 KiB, `timeCost` 2, `parallelism` 1 (OWASP baseline).
- **Sessions:** opaque 256-bit random token, stored **hashed** (SHA-256) in `Session`; cookie is
  `HttpOnly; Secure; SameSite=Lax; Path=/` with 30-day rolling expiry and 7-day idle timeout.
- **CSRF:** SameSite=Lax + `Origin` check on every mutating request.
- **Rate limits:** login 5/min/IP and 10/hour/email; register 5/hour/IP; attempt submit 20/min/user;
  hint 10/min/user; support ticket 5/hour/IP. Stored in Postgres for v1 (no Redis dependency).
- **Password policy:** min 10 chars, blocked against a small common-password list; no forced complexity
  theatre, no periodic rotation.
- **RBAC:** `requireRole()` guard in every protected handler; role read from the session row, never from
  a request body or JWT claim the client controls.

---

## 6. Security requirements

1. All access decisions (tier, entitlement, subscription, ownership) computed **server-side** per request
   in `domain/access` and enforced before content is serialised.
2. Answers/explanations are never sent with assessment questions — only with a submitted attempt.
3. Consultant/director responses are projected: no emails, phones or passwords in payloads.
4. Input validation on every route with Zod; reject unknown fields on mutations.
5. Output escaping by React; no `dangerouslySetInnerHTML` on user or admin content — lesson bodies are
   sanitised HTML via a strict allowlist.
6. Security headers: CSP (no `unsafe-eval` in production), `X-Content-Type-Options`, `Referrer-Policy`,
   `Permissions-Policy`, HSTS in production.
7. Secrets only in `.env` (never in the client bundle — only `NEXT_PUBLIC_*` reaches the browser, and
   nothing sensitive may use that prefix).
8. Audit log for auth events, payment decisions, entitlement changes and content publication.
9. Uploads (resources) limited to PDF/PNG/JPEG, ≤ 20 MB, stored outside the web root and served through
   an authenticated route.

---

## 7. Performance requirements

- Server Components + streaming; no client-side data waterfall on first paint.
- Images: `next/image`, sized, lazy below the fold.
- Bundle budget: ≤ 180 KB JS gzipped on public pages.
- Query budget: ≤ 6 queries per page render; list endpoints paginated (default 20, max 100).
- Database indexes as listed in §3; `EXPLAIN` check on the leaderboard and progress queries.
- Caching: static for public marketing content; `no-store` for authenticated pages and API.

---

## 8. Environment variables (`.env.example`)

```
DATABASE_URL=postgresql://gce:gce@localhost:5432/gce_hub
SESSION_SECRET=replace-with-32-byte-random
APP_URL=http://localhost:3000
NODE_ENV=development
SMTP_URL=                      # optional; dev logs emails instead
UPLOAD_DIR=./.uploads
PAYMENT_PROVIDER=manual        # manual | (future provider)
PAYMENT_PROVIDER_KEY=          # unused in v1
CONTACT_EMAIL=                 # configurable placeholder
WHATSAPP_NUMBER=               # configurable placeholder
SOCIAL_FACEBOOK_URL=           # configurable placeholder
SOCIAL_INSTAGRAM_URL=
SOCIAL_TELEGRAM_URL=
SOCIAL_TIKTOK_URL=
SOCIAL_YOUTUBE_URL=
```

---

## 9. Testing strategy

| Level | Tool | Covers |
| --- | --- | --- |
| Unit | Vitest | Access resolution, scoring, pass mark, streak transitions, key ledger, ranking tie-breaks, validation schemas |
| Integration | Vitest + test DB | Route handlers: 401/403/422 paths, payment confirmation → entitlement, locked topic read |
| E2E | Playwright | Register → choose level → open topic → practice → assessment → result → streak increments; admin publishes topic; consultant sees at-risk student |
| Accessibility | `axe-core` in Playwright | Core pages, no critical violations |
| Responsive | Playwright viewports | 360, 768, 1024, 1440 — assert no horizontal overflow |

Coverage gates: 90% on `server/domain`, 70% overall on `server/`.

---

## 10. Deployment requirements

- Node 22 LTS, PostgreSQL 16, one web process (`next start`) behind a TLS-terminating proxy.
- Migrations run as a separate release step (`prisma migrate deploy`), never on request.
- Health check `GET /api/health` returns `{ status, db }`.
- Backups: nightly logical dump, 14-day retention; restore drill documented in `08-launch-checklist.md`.
- Local development: `docker compose up` (db) + `npm run dev`; identical schema via migrations.

---

## 11. Risks and mitigations

| Risk | Impact | Mitigation |
| --- | --- | --- |
| Content licensing unclear | Legal exposure | Provenance flag on every item; only original/demonstration content ships until rights confirmed |
| Payment rail ambiguity | Cannot monetise | Entitlement model independent of provider; manual confirmation works day one |
| Single-maintainer codebase | Bus factor | Layered rules + tests + docs; domain has no framework dependency |
| Low-end devices / data cost | Drop-off | SSR, small bundles, no autoplay media, text-first lessons |
| Gaming the ranking/streak | Demotivation | Assessment-only qualification, minimum attempts, server-side scoring, rate limits |
