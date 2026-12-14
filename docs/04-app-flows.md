# GCE Success Hub — Stage 4: Application Flows

**Status:** Draft for approval · **Version:** 1.0

---

## 1. Student journey (first 15 minutes)

```
Landing (Home)
  → "Start with your level" → choose O/L or A/L
  → see subjects for that level (public, no account needed)
  → open a free topic → read one lesson → try 3 free practice questions
  → prompt: "Create a free account to keep your progress"
  → register → verify email → signed in, progress preserved
  → choose package (O/L 3,000 XAF / A/L 5,000 XAF) → payment instructions
  → admin confirms → entitlement active → full topic library unlocked
  → learning loop: topic → lesson → practice → assessment → result → next
```

Every step has one primary action. A visitor can always see the price of what they are about to unlock
before being asked to register.

---

## 2. Registration and login

**Register**
1. Fields: full name, display name (public in rankings), email, password, level of interest.
2. Server validates (Zod), normalises email, rejects duplicates with a non-enumerating message.
3. Argon2id hash; account created `emailVerified: false`; verification token emailed (dev: logged).
4. Verification link → account verified → session created → redirect to the chosen level.
5. Failure states: invalid email, weak password, duplicate account, rate limited — each with a plain
   sentence and the next action.

**Login**
1. Email + password → server verifies hash in constant time.
2. Success → new session row (hashed token), cookie set, redirect to role home:
   student → account overview; consultant → consultant dashboard; admin → admin dashboard;
   director → director overview.
3. Failure → generic "Email or password is incorrect" (no account enumeration), rate limited.
4. Lockout after 10 failures in 15 min per account → 15-minute cooldown with reset link.

**Session lifecycle:** rolling 30-day expiry, 7-day idle timeout, logout deletes the row, password change
or admin suspension deletes all sessions for that user.

**Role gating:** a student requesting `/admin/*` or `/api/admin/*` gets 403 and a "Not available for your
account" screen with a route back — never a silent redirect, never a partially rendered dashboard.

---

## 3. Learning and assessment loop

```
Subject
  → Topic list (ordered, status per topic)
  → Topic
      ├─ Lessons (1..n)  ── mark as read ──▶ progress
      └─ Practice (untimed, immediate feedback, hints cost keys)
  → Assessment (timed, answers hidden until submit)
  → Result
      ├─ score, pass/fail, per-question explanation
      ├─ topic marked complete (lessons read + score ≥ pass mark)
      └─ next action: next topic | retry | revise weakest topic
```

**Server rules**
- Assessment questions and options are returned without correctness or explanations.
- Submission is scored server-side in one transaction; the client cannot send a score.
- Attempt limit: 3 per assessment per day (configurable); retries keep the best score.
- Timer enforced by `startedAt` on the attempt row — a late submission is scored but flagged `late`.
- Free tier: 3 practice questions per day, counted server-side; assessment requires entitlement.
- Topic completion recomputed by the server after each attempt; the UI only reflects it.

**Feedback quality:** each answer explanation states why the correct option is correct and, where
possible, why the chosen distractor is wrong. Explanations are authored content — never generated on the
fly and presented as official.

---

## 4. Access, payment and subscription

```
Choose package (O/L 3,000 XAF | A/L 5,000 XAF)
  → Payment instructions screen (method, reference format, "payment is not automatic yet" notice)
  → Student submits reference + amount + screenshot (optional)
  → Payment = PENDING  → admin reviews → CONFIRMED | REJECTED
  → CONFIRMED → Entitlement created (level, startsAt, expiresAt)
  → Student sees "O/L package active until <date>"
```

- Only `CONFIRMED` payments create entitlements; confirmation writes an audit log entry.
- Entitlement expiry is checked on every protected read; an expired package downgrades to free tier with
  a banner and a renew action — content is never deleted.
- Refund → entitlement revoked (record kept), access reverts to free tier.
- Subscription-restricted features (weekly ranking, comparative insights, institution reports) require an
  active entitlement **and** an active subscription period; the UI labels these separately from package
  content so the distinction is obvious.
- Locked content always shows: what is locked, which package unlocks it, the price in XAF, and a CTA.

---

## 5. Engagement flows

**Streak**
- On a submitted assessment, if no other submission exists that calendar day (Africa/Douala), the streak
  increments: yesterday's streak + 1, else 1. `bestStreak` updated when exceeded.
- Missed day → streak resets to 1 on the next qualifying submission; best streak is preserved.
- The streak card states the qualifying rule in one line: "Submit an assessment today to keep your streak."

**Keys**
- Daily allowance granted on the first authenticated request of the day (idempotent per user per day).
- Spending a key on a hint writes a ledger row (`+3 daily`, `-1 hint`) so balance is always auditable.
- Hints are per question per student, single reveal; no key can be spent twice for the same hint.
- Free tier receives 1 key/day; package holders 3/day; allowance never carries over.

**Weekly ranking**
- Week = Monday 00:00 → Sunday 23:59 Africa/Douala.
- Rank by assessments passed, then average score, then earliest submission time.
- Minimum 2 submitted assessments to appear; display name only; opted-out students are excluded.
- Shown to subscribers only; students always see their own position and what would move them up.

---

## 6. Administration flows

**Publish a topic**
1. Admin → Academic structure → subject → "Add topic".
2. Fill title, position, level/category inheritance, provenance, free/paid flag.
3. Add lessons (sanitised rich text) and question items (stem, 2–5 options, correct option,
   explanation, optional hint).
4. Save as `DRAFT` → preview as student → `PUBLISHED`.
5. Publishing writes an audit log entry and invalidates the subject outline cache.

**Confirm a payment**
1. Admin → Payments → filter `PENDING`.
2. Verify reference against the Mobile Money statement.
3. Confirm (creates entitlement, extends if already active) or Reject (requires a reason).
4. Student sees the updated access status immediately; both actions are audited.

**Suspend an account**
1. Admin → Students → open student → Suspend with a reason.
2. All sessions deleted; login blocked with a support path; learning records retained.

---

## 7. Consultant and director flows

**Consultant**
1. Opens dashboard → assigned students with risk pill (on track / slipping / at risk).
2. Risk is rule-based: no submission in 7 days, or average score dropping ≥ 15 points, or < 30% topic
   completion after 14 days.
3. Opens a student → progress, assessment history, notes.
4. Writes a report (observation + recommendation) → visible to director and admin; the student sees a
   summary of recommendations, never internal notes.

**Director**
1. Opens overview → KPIs (active students, submissions this week, completion %, revenue confirmed).
2. Trends: participation and average score by week; access by level; consultant report list.
3. Read-only; exports CSV. No individual student records beyond aggregate counts.

---

## 8. Error and edge-case behaviour

| Situation | Behaviour |
| --- | --- |
| Session expired mid-assessment | Answers preserved locally, prompt to sign in again, attempt resumed if within timer |
| Network lost on submit | Retry with the same idempotency key; no duplicate attempt |
| Entitlement expires mid-topic | Current lesson readable, next action offers renewal |
| Empty subject (no published topics) | EmptyState: "Content for this subject is being prepared" + notify-me |
| Assessment with no questions | Hidden from students; admin sees a validation warning |
| Duplicate payment confirmation | Idempotent: second confirmation is a no-op with a notice |
| Content unpublished while a student reads it | Student finishes current lesson; next request shows it is unavailable |
