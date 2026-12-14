# GCE Success Hub — Stage 1: Product Requirements Document (PRD)

**Brand:** GCE Success Hub · **Signature:** Mr Collins 💯🙏
**Market:** Cameroon · **Status:** Draft for approval · **Version:** 1.0

---

## 1. Product vision

GCE Success Hub is a structured digital learning environment for Cameroon GCE Ordinary Level (O/L)
and Advanced Level (A/L) candidates. It is **not** a school website and **not** a document dump. It is
a guided study system: a student chooses a level and subject, works through ordered topics, practices,
is assessed, sees exactly what they have mastered, and is told what to do next.

The platform also gives schools, consultants and management a professional view of learning activity
and outcomes, without exposing private student data.

### Product principles

1. **Guidance over volume.** Every screen answers "where am I, what can I do, what next?".
2. **Learning, not clicking.** Streaks and ranks are earned by completed assessments only.
3. **Accessibility first.** Plain language, readable type, keyboard support, touch targets.
4. **Server-side truth.** Access, subscription and scoring rules are enforced on the backend.
5. **Honest content.** No invented papers, syllabi or official answers. Demonstration data is labelled.

---

## 2. Target users

| # | Segment | Who | Primary need |
| --- | --- | --- | --- |
| U1 | O/L students | Form 4–5 candidates | Pass GCE O/L with structured revision |
| U2 | A/L students | Lower/Upper Sixth candidates | Master A/L subjects and practice under exam conditions |
| U3 | Independent learners | Adults / repeaters improving capacity | Self-paced topic learning without an institution |
| U4 | Educational institutions | Schools, centres, NGOs | Bulk access, cohort progress reporting |
| U5 | Consultants | Academic advisers | Monitor assigned students, flag at-risk learners, report |
| U6 | Administrators | Platform operators | Manage content, students, packages, payments |
| U7 | Director / Management | Owners, school leadership | Summarised operational and performance reporting |

### Personas (abbreviated)

- **Bih, 17 — O/L Science student, Bamenda.** Android phone, intermittent data, low budget. Needs
  short lessons, offline-tolerant pages, and one clear next action. Pays 3,000 XAF once for O/L access.
- **Nadege, 19 — A/L Commercial, Douala.** Studies at night. Wants topic checklists, timed practice and
  a weekly rank to stay motivated. Pays 5,000 XAF for A/L access.
- **Mr Collins — Administrator/Consultant.** Creates subjects and topics, uploads resources, confirms
  Mobile Money payments, reviews which students are falling behind.
- **Mrs Achu — Director.** Opens one dashboard weekly: active students, completion trends, revenue,
  consultant reports.

---

## 3. Problems being solved

| ID | Problem | Consequence today | Product response |
| --- | --- | --- | --- |
| P1 | Scattered materials (WhatsApp PDFs, photocopies) | Students can't find or sequence content | Organised level → subject → topic library |
| P2 | No feedback loop | Students re-read without testing | Practice + assessments with answer explanations |
| P3 | No visibility of progress | Students don't know what is outstanding | Topic completion, performance records, next-step recommendation |
| P4 | Low motivation, inconsistent habits | Cramming | Daily streak (assessment-earned), learning keys, weekly rank |
| P5 | Payments handled informally | Unclear access, disputes | Defined packages, recorded payments, server-enforced access |
| P6 | Teachers/consultants can't see who needs help | Late intervention | Consultant watchlists and at-risk flags |
| P7 | Management lacks operational data | Blind decisions | Director overview with trends and summaries |

---

## 4. Scope

### 4.1 Academic structure (FR-ACAD)

- **FR-ACAD-1** Two academic levels: O/L and A/L.
- **FR-ACAD-2** Four categories per level: Commercial, Technical, Arts, Science.
- **FR-ACAD-3** Subjects belong to a level and may belong to one or more categories. English Language,
  Food Science and Logic must be representable (e.g. English Language across Arts/Science/Commercial,
  Food Science under Science/Technical, Logic under Arts/Commercial).
- **FR-ACAD-4** A subject contains ordered **topics**; a topic contains **lessons** (reading material)
  and **question items**.
- **FR-ACAD-5** Administrators manage levels, categories, subjects, topics, lessons, question items and
  resources from the dashboard — no code changes, no deploys.
- **FR-ACAD-6** Content states: `DRAFT`, `PUBLISHED`, `ARCHIVED`. Only `PUBLISHED` is student-visible.
- **FR-ACAD-7** Every content record carries a provenance flag: `OFFICIAL_SOURCE`, `LICENSED`,
  `ORIGINAL` or `DEMONSTRATION`. Demonstration content is visibly badged.

### 4.2 Learning journey (FR-LEARN)

- **FR-LEARN-1** Guided path: level → subject → topic → lesson → practice → assessment → results → next.
- **FR-LEARN-2** Topics are ordered by `position`; a subject shows completed / in-progress / not-started.
- **FR-LEARN-3** Topic completion requires finishing its lessons **and** passing its assessment at the
  subject's configured pass mark (default 50%).
- **FR-LEARN-4** Practice questions give immediate correctness feedback plus an explanation.
- **FR-LEARN-5** Assessments are timed (per-assessment duration), scored server-side, and reveal answers
  and explanations only after submission.
- **FR-LEARN-6** After each assessment the student sees: score, pass/fail, per-question review, updated
  topic status, and the recommended next action (next lesson, retry, or revise weak topic).
- **FR-LEARN-7** Learning recommendations are rule-based and explainable (no opaque scoring): weakest
  topic by accuracy → recommend revision; all topics passed → recommend next subject/level.

### 4.3 Engagement and motivation (FR-ENGAGE)

- **FR-ENGAGE-1 Daily streak.** A day counts toward the streak only when the student **submits an
  assessment** that day. Opening the app, reading a lesson or answering practice questions does not count.
  Streak = consecutive days with ≥1 submitted assessment. Longest streak is retained separately.
- **FR-ENGAGE-2 Learning keys.** Students receive a daily allowance of keys (default 3, granted on first
  authenticated request of a calendar day, Africa/Douala). One key reveals one hint on one question.
  Hints are single-use per question per student. No keys are earned by clicking.
- **FR-ENGAGE-3 Weekly ranking.** Ranked by assessments passed that week, tie-broken by average score,
  then earliest submission. Minimum 2 submitted assessments to appear. Display name is the student's
  chosen display name (never email, phone or full legal name). Rankings reset weekly.
- **FR-ENGAGE-4 Performance records.** Per assessment: score, duration, date. Per topic: attempts,
  best score, accuracy, status. Per subject: completion %, average score, trend.
- **FR-ENGAGE-5 Fair-play limits.** No streak repair, no key purchase with keys, rate limits on
  assessment submission and hint requests, and no ranking incentive that rewards volume over accuracy.

### 4.4 Access, packages and payment (FR-ACCESS)

- **FR-ACCESS-1** Prices: **O/L package 3,000 XAF**, **A/L package 5,000 XAF**. Individual papers are
  never sold.
- **FR-ACCESS-2** Hybrid access tiers:
  - **Free** — browse subjects and topics, open topics marked `free`, read Exam Information, 3 practice
    questions per day, view own basic progress.
  - **Package (paid)** — full topic library for the purchased level, all practice and assessments,
    full performance records, streak and keys.
  - **Subscription-restricted** — weekly ranking participation and comparative insights, institution
    cohort reports. (Requires an active package plus an active subscription period.)
- **FR-ACCESS-3** Access is granted by an **entitlement** record per student per level with
  `startsAt` / `expiresAt`. All gating is enforced in the backend, never only in the UI.
- **FR-ACCESS-4** Payment state machine: `PENDING → CONFIRMED | REJECTED | REFUNDED`. Only `CONFIRMED`
  creates an entitlement.
- **FR-ACCESS-5** Until a payment provider is integrated and tested, confirmation is **manual by an
  administrator** against a Mobile Money reference, and the UI must state that payment is not yet
  automated. No provider is named as available.
- **FR-ACCESS-6** Students see, in plain language: current package, expiry date, and what is locked and why.

### 4.5 Pages and navigation (FR-NAV)

Required destinations: Home, Subjects, Past Papers, Revision, Study Resources, Exam Information,
Student Account, Help & Support. Plus role-gated: Administrator Dashboard, Consultant Dashboard,
Director/Management Overview, Institution Management.

- **FR-NAV-1** Navigation is identical in structure on mobile (bottom bar + menu), tablet and desktop.
- **FR-NAV-2** Icons always appear with a text label.
- **FR-NAV-3** Past Papers lists papers as part of the level package; opening a paper requires package
  access. Paper metadata (year, level, subject, session) is data, not invented content.
- **FR-NAV-4** Revision assembles practice from the student's weak topics.
- **FR-NAV-5** Locked destinations show a locked state with an explanation and a path to unlock — never
  a silent redirect.

### 4.6 Roles and management (FR-ROLE)

- **FR-ROLE-1** Roles: `STUDENT`, `CONSULTANT`, `ADMIN`, `DIRECTOR`. One role per account.
- **FR-ROLE-2 Administrator** — students and accounts, academic structure, resources, packages and
  entitlements, payments review, assessment content, platform activity log.
- **FR-ROLE-3 Consultant** — read-only access to assigned students: progress, assessment history,
  at-risk list, and authored recommendations/reports.
- **FR-ROLE-4 Director** — read-only aggregated dashboards: participation, performance trends,
  subscription/access summaries, consultant reports.
- **FR-ROLE-5 Institution Management** — an institution record groups students and consultants; an
  institution manager sees only their own cohort. (Phase 2 unless required earlier.)
- **FR-ROLE-6** Students must never reach administrative routes, data or APIs. Authorisation is
  enforced per request on the server, not by hiding menu items.

### 4.7 Support and communication (FR-SUPPORT)

- **FR-SUPPORT-1** Help & Support page with FAQs, a contact form (stored as a support ticket) and
  clearly labelled social channels.
- **FR-SUPPORT-2** All social handles, phone numbers and email addresses are **configurable
  placeholders** until official details are supplied. No invented URLs or numbers may ship as real.
- **FR-SUPPORT-3** Social icons link only when a real URL is configured; otherwise they render as
  disabled "coming soon" items.

---

## 5. Non-functional requirements

| ID | Requirement |
| --- | --- |
| NFR-1 | Responsive from 320 px to 1920 px; no horizontal scroll at any supported width |
| NFR-2 | WCAG 2.1 AA: contrast ≥ 4.5:1 for body text, visible focus rings, full keyboard operation, semantic landmarks |
| NFR-3 | First meaningful content on a mid-range Android phone on 3G in ≤ 3 s (server-rendered pages, no blocking third-party scripts) |
| NFR-4 | All mutations validated server-side; client validation is a convenience only |
| NFR-5 | Passwords hashed with Argon2id; no secret in client bundles |
| NFR-6 | Access/subscription rules enforced in the backend on every read of protected content |
| NFR-7 | Structured error handling with request IDs; no stack traces or SQL in responses |
| NFR-8 | Data minimisation: no student data in URLs, logs or ranking output beyond display name |
| NFR-9 | Testable: unit tests for rules (access, scoring, streak, keys), integration tests for API routes |
| NFR-10 | Portable to local VS Code: Node + PostgreSQL only, `.env.example`, migrations, documented scripts |

---

## 6. Business model

- **Revenue:** one-off level package — O/L 3,000 XAF, A/L 5,000 XAF — plus optional institution licences
  (per-cohort, priced separately, not fixed here).
- **No per-paper sales.** Past papers are included in the level package.
- **Cost drivers:** content production and review, hosting, payment fees, consultant time.
- **Unit economics to watch:** activation (registered → first assessment), conversion (free → package),
  retention (weekly active learners), package renewal after expiry.
- **Pricing is fixed by the brief and must not be hardcoded in components** — it lives in a package
  table so it can change without a deploy.

---

## 7. Success criteria

| Metric | Target (first full term) |
| --- | --- |
| Registered students | 500 |
| Free → package conversion | ≥ 15% |
| Activation: registered → first assessment submitted | ≥ 60% within 7 days |
| Weekly active learners (≥1 assessment/week) | ≥ 40% of package holders |
| Topic completion rate among active learners | ≥ 50% of topics in their chosen subject |
| Average assessment score uplift | +10 points between first and fifth assessment |
| Support tickets resolved | ≥ 90% within 48 h |
| Accessibility | No critical axe violations on core pages |
| Mobile usability | ≥ 95% of sessions error-free on 360 px width |

---

## 8. Explicitly out of scope (v1)

- Live video classes, tutor chat and voice rooms.
- Automated payment gateway integration (interface defined; provider chosen and tested later).
- Official GCE Board syllabus or past-paper republication without verified licensing.
- Native mobile apps (responsive web only).
- Certificates with legal/official standing.
- AI-generated academic answers presented as authoritative.

---

## 9. Open decisions (need the owner's answer)

1. **Payment rail.** Which is the real collection method — MTN MoMo, Orange Money, or a card processor —
   and who confirms payments in v1? Default until answered: manual admin confirmation with a reference.
2. **Past-paper rights.** Are papers self-authored, licensed, or will only paper *metadata* be listed?
   Default: metadata + original practice sets, clearly labelled.
3. **Official contact details** (email, phone, WhatsApp, social handles).
4. **Subscription-restricted features.** Confirm the proposal: weekly ranking + comparative insights +
   institution reports are subscription-only.
5. **Institution Management** in v1 or Phase 2. Default: Phase 2, schema prepared now.
6. **Content volume at launch** — how many subjects/topics per level must be populated before launch.
