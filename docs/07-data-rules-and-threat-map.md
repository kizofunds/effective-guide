# GCE Success Hub — Data Rules & Threat Map

**Status:** Draft for approval · **Version:** 1.0

---

## Part A — Data model

Conventions: `id` is `cuid()`; timestamps are `timestamptz` (UTC); money is `Int` in XAF (no decimals);
status fields are Postgres enums; every mutable content row has `createdAt` / `updatedAt`.

### A1. Identity

| Entity | Key fields | Relationships | Rules |
| --- | --- | --- | --- |
| `User` | `email` (unique), `passwordHash`, `fullName`, `displayName`, `role`, `emailVerifiedAt`, `suspendedAt`, `archivedAt`, `levelOfInterestId` | 1–n `Session`, `Attempt`, `Entitlement`, `Payment`, `SupportTicket`; 1–1 `StreakRecord` | Email normalised + unique; `displayName` unique (case-insensitive) among active users; role never client-settable |
| `Session` | `tokenHash` (unique), `userId`, `expiresAt`, `lastSeenAt`, `userAgent`, `ip` | n–1 `User` | Token stored hashed; cascade delete with user |
| `PasswordResetToken` | `tokenHash`, `userId`, `expiresAt`, `usedAt` | n–1 `User` | Single use, 1 h expiry |

### A2. Academic structure

| Entity | Key fields | Relationships | Rules |
| --- | --- | --- | --- |
| `AcademicLevel` | `code` (`OL`/`AL`, unique), `name`, `position` | 1–n `Subject`, `Package` | Two rows only in v1 |
| `Category` | `code`, `name`, `levelId` (nullable = both levels), `position` | 1–n `SubjectCategory` | Commercial, Technical, Arts, Science |
| `Subject` | `slug` (unique), `name`, `levelId`, `description`, `status`, `position`, `provenance`, `archivedAt` | n–1 `AcademicLevel`; n–n `Category` via `SubjectCategory`; 1–n `Topic`, `PastPaper`, `Assessment` | Slug immutable once published; `status ∈ DRAFT/PUBLISHED/ARCHIVED` |
| `SubjectCategory` | `subjectId`, `categoryId` | — | Composite unique pair; a subject may sit in several categories |
| `Topic` | `subjectId`, `title`, `position`, `status`, `isFree`, `passMarkPct` (default 50), `provenance` | n–1 `Subject`; 1–n `Lesson`, `QuestionItem`, `Assessment`, `Resource` | `position` unique per subject; unpublished topics invisible to students |
| `Lesson` | `topicId`, `title`, `bodyHtml` (sanitised), `position`, `estimatedMinutes`, `status` | n–1 `Topic` | Body sanitised on write; no scripts/iframes |
| `Resource` | `topicId` (nullable), `title`, `type` (`PDF`/`LINK`/`IMAGE`), `filePath`/`url`, `status` | n–1 `Topic` | Uploads ≤ 20 MB, allowlisted types |
| `PastPaper` | `levelId`, `subjectId`, `year`, `session` (`JUNE`/`NOVEMBER`), `title`, `filePath` (nullable), `provenance`, `status` | n–1 `Subject` | Metadata-only allowed when rights are unconfirmed; never sold individually |
| `QuestionItem` | `topicId`, `stem`, `options` (JSON array), `correctIndex`, `explanation`, `hint`, `difficulty` (`EASY`/`MEDIUM`/`HARD`), `status` | n–1 `Topic` | 2–5 options; `correctIndex` within bounds; `correctIndex` and `explanation` never serialised to a student before submission |

### A3. Assessment and progress

| Entity | Key fields | Relationships | Rules |
| --- | --- | --- | --- |
| `Assessment` | `topicId`, `title`, `durationMinutes`, `questionCount`, `passMarkPct`, `attemptsPerDay`, `status` | n–1 `Topic`; 1–n `AssessmentQuestion`, `Attempt` | `questionCount` ≤ linked questions; cannot publish with zero questions |
| `AssessmentQuestion` | `assessmentId`, `questionItemId`, `position` | — | Composite unique; ordered |
| `Attempt` | `assessmentId`, `userId`, `startedAt`, `submittedAt`, `scorePct`, `passed`, `late`, `idempotencyKey` (unique per user) | 1–n `AttemptAnswer` | Scored server-side in one transaction; `scorePct` 0–100; duplicate key returns the existing attempt |
| `AttemptAnswer` | `attemptId`, `questionItemId`, `selectedIndex`, `isCorrect`, `hintUsed` | — | `isCorrect` computed server-side only |
| `TopicProgress` | `userId`, `topicId`, `lessonsRead` (count), `bestScorePct`, `attempts`, `completedAt` | — | Unique (user, topic); completion = all lessons read AND best score ≥ pass mark |
| `LearningKeyLedger` | `userId`, `day` (date), `delta`, `reason` (`DAILY_GRANT`/`HINT_SPEND`/`ADMIN_ADJUST`), `refId` | — | Balance = sum of deltas; daily grant unique per (user, day, reason); balance never negative |
| `HintUse` | `userId`, `questionItemId`, `usedAt` | — | Unique (user, question) — a hint is revealed once |
| `StreakRecord` | `userId` (unique), `currentDays`, `bestDays`, `lastQualifiedDay` | 1–1 `User` | Only an assessment submission updates it; recomputed from `Attempt` on repair |
| `LeaderboardSnapshot` | `weekStart`, `userId`, `passedCount`, `avgScore`, `firstSubmissionAt`, `rank` | — | Unique (weekStart, userId); regenerated server-side; display name only |

### A4. Commerce and access

| Entity | Key fields | Relationships | Rules |
| --- | --- | --- | --- |
| `Package` | `levelId`, `name`, `priceXaf`, `durationDays`, `isActive` | n–1 `AcademicLevel` | O/L 3,000 XAF, A/L 5,000 XAF; price editable without deploy |
| `Payment` | `userId`, `packageId`, `amountXaf`, `method`, `reference`, `proofPath`, `status`, `reviewedById`, `reviewedAt`, `rejectionReason` | n–1 `User`/`Package` | `status ∈ PENDING/CONFIRMED/REJECTED/REFUNDED`; only CONFIRMED creates an entitlement; confirmation idempotent |
| `Entitlement` | `userId`, `levelId`, `paymentId`, `startsAt`, `expiresAt`, `revokedAt` | — | Unique active per (user, level); expiry checked per request |
| `Subscription` | `userId`, `plan`, `startsAt`, `endsAt`, `status` | — | Gates subscription-only features (ranking, comparative insights) |
| `Institution` | `name`, `type`, `contactEmail`, `status` | 1–n `InstitutionMember` | Phase 2 surface, schema prepared |
| `InstitutionMember` | `institutionId`, `userId`, `role` | — | Unique (institution, user) |
| `ConsultantAssignment` | `consultantId`, `studentId`, `assignedAt`, `endedAt` | — | Unique active pair; consultants see only assigned students |
| `ConsultantReport` | `consultantId`, `studentId`, `summary`, `recommendation`, `visibility` (`STUDENT_VISIBLE`/`INTERNAL`), `periodStart`, `periodEnd` | — | Internal notes never serialised to students |
| `SupportTicket` | `userId` (nullable), `name`, `email`, `subject`, `message`, `status`, `handledById` | — | Rate limited; message length capped |
| `AuditLog` | `actorId` (nullable), `action`, `entity`, `entityId`, `metadata` (JSON, no PII), `ip`, `createdAt` | — | Append-only; no update/delete route |
| `AppSetting` | `key` (unique), `value` (JSON) | — | Holds configurable placeholders: social URLs, contact email, WhatsApp number |

### A5. Validation rules (server, Zod)

- Email: RFC-compliant, ≤ 254 chars, normalised. Display name: 2–40 chars, letters/numbers/spaces, unique.
- Password: ≥ 10 chars, ≤ 128, blocklist check.
- Money: integer ≥ 0, ≤ 1,000,000 XAF; package price must match the amount recorded on a payment before confirmation.
- Percentages: 0–100 integers. Durations: 1–240 minutes.
- Text: titles ≤ 160 chars; lesson body ≤ 200,000 chars sanitised; explanation ≤ 4,000 chars.
- Pagination: `page ≥ 1`, `pageSize 1–100` (default 20).
- Enums validated against the enum, not free strings; unknown fields rejected on mutations.

### A6. Relationship rules

- Deleting a `Subject` archives it (`archivedAt`) — attempts and progress must survive.
- Deleting a `Topic` is blocked while published assessments have attempts; archive instead.
- A `User` is archived, never hard-deleted, so aggregate reporting stays correct.
- `Payment`, `Entitlement`, `AuditLog` rows are never hard-deleted.
- Cascades: `Session`, `PasswordResetToken`, `AttemptAnswer`, `HintUse` delete with their parent.

---

## Part B — Threat map

Scale: Likelihood / Impact = Low · Medium · High. Every High/High row must have a shipped mitigation
before launch.

| # | Threat | Vector | L / I | Mitigation |
| --- | --- | --- | --- | --- |
| T1 | Student reads paid content without a package | Guessing topic ids, calling APIs directly | High / High | Entitlement check inside every content service; 403 tests per route; no content in page props when locked |
| T2 | Student forges an assessment score | Editing the request payload | Medium / High | Score computed from stored answers server-side; client score ignored; `AttemptAnswer.isCorrect` written by server only |
| T3 | Answers leaked before submission | Assessment payload includes `correctIndex` | Medium / High | Explicit field projection; automated test asserting absence of `isCorrect`/`explanation` in the assessment response |
| T4 | Credential stuffing / brute force | Automated login attempts | High / Medium | Argon2id, per-IP and per-email limits, lockout, generic errors, verification required for paid content |
| T5 | Privilege escalation to admin | Tampering with role fields, IDOR on admin routes | Medium / High | Role read from session row only; `requireRole` on every admin route; role not in any request schema |
| T6 | IDOR on another student's records | Changing ids in URLs | Medium / High | `assertOwnership` on attempts, progress, payments; consultant access limited to active assignments |
| T7 | Session theft (XSS or shared device) | Injected script, stolen cookie | Medium / High | HttpOnly + Secure cookies, CSP without `unsafe-inline` for scripts, sanitised rich text, session list + revoke |
| T8 | CSRF on payment or content actions | Cross-site form post | Low / High | SameSite=Lax, `Origin` check on mutations, no state change via GET |
| T9 | Payment fraud (fake reference/proof) | Fabricated Mobile Money screenshot | High / Medium | Manual admin verification against statement; reference format validation; duplicate-reference detection; audit trail |
| T10 | Payment confirmation replay | Re-submitting a confirmation request | Low / Medium | Idempotent confirmation; unique entitlement per (user, level); audit entry per decision |
| T11 | Streak/ranking gaming | Scripted submissions, trivial retries | High / Medium | Assessment-only qualification, 3 attempts/day cap, minimum 2 assessments, server timestamps, rate limits |
| T12 | Learning-key abuse | Parallel hint requests | Medium / Low | Unique (user, question) hint, ledger with non-negative balance, transactional spend, rate limit |
| T13 | Mass data harvesting | Scraping subject/content endpoints | Medium / Medium | Public endpoints return outlines only; content requires entitlement; pagination caps; rate limits |
| T14 | PII exposure in dashboards/logs | Over-broad projections | Medium / High | Role-scoped projections, no PII in logs, code review checklist item, tests asserting absent fields |
| T15 | Malicious upload | Script disguised as PDF, path traversal | Low / High | MIME + extension allowlist, size cap, storage outside web root, served with `Content-Disposition: attachment`, randomised filenames |
| T16 | Stored XSS via admin rich text | Injected `<script>` in lesson body | Medium / High | Server-side sanitisation with allowlist on write, sanitised again on render, CSP backstop |
| T17 | Dependency compromise | Malicious transitive package | Medium / Medium | Minimal dependency set, `npm audit` in CI, lockfile committed, no postinstall scripts from untrusted packages |
| T18 | Denial of service on expensive endpoints | Leaderboard/aggregate queries | Medium / Medium | Indexes, weekly snapshots instead of live aggregation, pagination, rate limits |
| T19 | Insider misuse (admin) | Unauthorised entitlement grant | Low / High | Audit log on every grant/confirm/role change, no hard deletes, reviewable trail |
| T20 | Unlicensed content published | Copyright claim | Medium / High | Provenance flag required, publication blocked without it, demonstration badge, takedown procedure |
| T21 | Backup loss / corruption | Failed restore | Low / High | Nightly dumps, 14-day retention, monthly restore drill recorded |
| T22 | Preview/temporary overrides leaking to production | Sandbox flags in shared config | Low / Medium | Preview overrides gated on an exact flag check; documented in setup notes; verified with the flag unset |

**Residual risk accepted for v1:** manual payment confirmation (T9) depends on human diligence; mitigated
by reference matching, duplicate detection and audit. Revisit when a real payment provider is integrated.
