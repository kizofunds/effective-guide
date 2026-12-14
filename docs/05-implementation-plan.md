# GCE Success Hub — Stage 5: Implementation Plan

**Status:** Awaiting approval · **Version:** 1.0

---

## 1. Milestones

Each milestone ends with a working, deployable app — never a broken trunk.

| # | Milestone | Deliverable | Exit criteria |
| --- | --- | --- | --- |
| M0 | **Foundation** | Next.js + TS + Tailwind scaffold, design tokens, UI primitives, Prisma + Postgres, migrations, seed of levels/categories/subjects, health endpoint, CI (typecheck, lint, unit tests) | `docker compose up` → home page renders; `/api/health` returns db ok |
| M1 | **Auth & roles** | Register, login, logout, verification, password reset, sessions, RBAC guards, role home routing | E2E: register → verify → login → land on correct role home; student blocked from `/admin` |
| M2 | **Academic structure** | Levels, categories, subjects, topics, lessons, resources; admin CRUD with draft/publish; public subject browsing with locked flags | Admin publishes a topic; it appears to students and is absent while draft |
| M3 | **Learning loop** | Lesson viewer, practice with feedback, assessments (timed, server-scored), results with explanations, topic completion, recommendations | E2E: complete topic end-to-end; score cannot be forged |
| M4 | **Access & payment** | Packages (O/L 3,000 / A/L 5,000 XAF), entitlements, payment records, manual admin confirmation, locked-state UX, expiry | Confirming a payment unlocks exactly one level; expiry downgrades to free tier |
| M5 | **Engagement** | Streak (assessment-earned), daily keys + hint ledger, weekly ranking, performance records | Streak does not increment on login; keys are idempotent per day; ranking tie-breaks verified |
| M6 | **Management** | Admin dashboard (students, activity, payments), consultant dashboard + reports, director overview with charts and CSV export | Each role sees only its permitted data; consultant payloads contain no PII |
| M7 | **Content & polish** | Past papers listing, revision builder from weak topics, exam information, help/support tickets, empty/error states, accessibility pass | axe: no critical issues on core pages; no horizontal scroll at 360/768/1024/1440 |
| M8 | **Hardening & handover** | Rate limits, security headers, audit coverage, backups, seed demo data, README + API docs + VS Code setup | Launch checklist signed off |

**Phase 2 (after launch):** Institution Management, real payment provider integration, offline lesson
caching, parent/guardian views.

---

## 2. Dependencies and order

```
M0 ─┬─ M1 ─┬─ M2 ─┬─ M3 ─┬─ M4 ─┬─ M5
    │      │      │      │      └─ M6 ─ M7 ─ M8
    └──────┴──────┴──────┘
```

- M4 needs M2 (content to gate) and M1 (identity to entitle).
- M5 needs M3 (assessments drive streak, keys gate hints, ranking reads attempts).
- M6 needs M1 + M5 data to be meaningful; it can start read-only against seeded data.
- Content authoring (real subject material) runs in parallel with M2–M3 and is the long-lead item.

---

## 3. Testing strategy per milestone

| Milestone | Must pass before merge |
| --- | --- |
| M0 | Typecheck, lint, unit suite, health check in CI |
| M1 | Auth E2E (register/login/logout/reset), RBAC matrix test, session-expiry test |
| M2 | CRUD integration tests, draft/publish visibility tests, audit entries written |
| M3 | Scoring unit tests (incl. partial/late attempts), E2E learning loop, answer-leak test (assert no `isCorrect` in assessment payload) |
| M4 | Entitlement resolution unit tests, payment state-machine tests, locked-read 403 tests |
| M5 | Streak boundary tests (midnight Africa/Douala, missed day), key ledger idempotency, ranking tie-break tests |
| M6 | Role-scoped payload tests (no email/phone leakage), chart render, CSV export |
| M7 | axe-core on 8 core pages, viewport overflow checks, empty/error state coverage |
| M8 | Rate-limit tests, header checks, backup restore drill |

Manual QA checklist per release: one full student journey on a 360 px device, one admin publish cycle,
one consultant report, keyboard-only pass through the learning loop.

---

## 4. Deployment requirements

- **Environments:** local (Docker Postgres + `npm run dev`), staging, production.
- **Release steps:** build → `prisma migrate deploy` → restart web → `/api/health` smoke check → smoke
  login on staging → promote.
- **Rollback:** previous image tag redeploy; migrations are forward-only, so destructive changes are
  split across two releases (add column → backfill → switch → drop later).
- **Backups:** nightly `pg_dump`, 14-day retention, monthly restore drill recorded in the launch checklist.
- **Monitoring:** uptime on `/api/health`, error-rate alert on 5xx, slow-query log, disk alert for uploads.
- **Secrets:** environment variables only; `.env.example` documents every key with no real values.

---

## 5. Effort estimate (one developer, part-time)

| Milestone | Estimate |
| --- | --- |
| M0 Foundation | 3–4 days |
| M1 Auth & roles | 4–5 days |
| M2 Academic structure | 6–8 days |
| M3 Learning loop | 8–10 days |
| M4 Access & payment | 4–5 days |
| M5 Engagement | 5–6 days |
| M6 Management dashboards | 7–9 days |
| M7 Content & polish | 6–8 days |
| M8 Hardening & handover | 3–4 days |
| **Total** | **≈ 7–9 weeks part-time** |

Content production (lessons, questions, explanations) is the true critical path and is estimated
separately per subject.

---

## 6. Definition of done (every milestone)

1. Feature works end to end in a browser, verified on mobile width.
2. Domain rules have unit tests; API routes have integration tests.
3. Access rules enforced server-side, with a test proving the UI is not the gate.
4. Empty, loading and error states exist.
5. Keyboard reachable; contrast and labels checked.
6. Docs updated (`docs/api.md`, README setup notes) in the same change.
7. No secret, real credential or unlicensed content committed.
