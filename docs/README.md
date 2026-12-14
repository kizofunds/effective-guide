# GCE Success Hub — Documentation

Staged documentation for the GCE Success Hub learning platform. Read in order.

| Stage | File | Covers |
| --- | --- | --- |
| 1 | [01-prd.md](01-prd.md) | Vision, users, problems, functional + non-functional requirements, business model, success criteria, open decisions |
| 2 | [02-trd.md](02-trd.md) | Architecture, stack, layering, database, API map, auth, security, performance, env vars, testing, deployment |
| 3 | [03-design-system.md](03-design-system.md) | Brand tokens, type scale, iconography, components, page layouts, responsive rules, accessibility, motion |
| 4 | [04-app-flows.md](04-app-flows.md) | Student journey, auth, learning loop, payment/access, engagement, admin/consultant/director, edge cases |
| 5 | [05-implementation-plan.md](05-implementation-plan.md) | Milestones M0–M8, dependencies, per-milestone testing, deployment, effort, definition of done |
| — | [06-security-and-auth.md](06-security-and-auth.md) | Security rules, auth/login/session rules, authorisation matrix |
| — | [07-data-rules-and-threat-map.md](07-data-rules-and-threat-map.md) | Full data model, validation rules, relationship rules, 22-row threat map |
| — | [08-launch-checklist.md](08-launch-checklist.md) | Pre-launch checklist with sign-off table |

## Design prototype

[`../prototype/design-preview.html`](../prototype/design-preview.html) — a self-contained clickable mockup of
Home, Subjects, Lesson & practice, Student account and Admin dashboard. It is a **design artefact for
approval**, not the application. Open it in a browser (no build step, no server).

## Status

Stages 1–5 are drafted and awaiting the owner's approval before Phase E (implementation) begins.
Open decisions that block or shape implementation are listed in `01-prd.md` §9.

## Working rules for implementation

1. Prices (O/L 3,000 XAF, A/L 5,000 XAF) live in the `Package` table — never hardcoded in a component.
2. No invented exam papers, syllabi, official answers, contact details or social URLs.
3. Demonstration content is flagged `DEMONSTRATION` and badged in the UI.
4. Access, scoring and engagement rules are enforced server-side; the UI only reflects them.
5. Payments are recorded and confirmed manually until a provider is integrated and tested; the UI says so.
