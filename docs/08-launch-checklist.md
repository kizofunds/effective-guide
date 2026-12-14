# GCE Success Hub — Launch Checklist

Use this before the first public release and again for every significant release.

---

## 1. Functional readiness

- [ ] Register → verify → login → role home works for each of the four roles.
- [ ] Student can browse subjects, open a free topic, read a lesson, do practice, take an assessment.
- [ ] Assessment result shows score, pass/fail, explanations and the next action.
- [ ] Topic completion updates only after lessons read + pass mark reached.
- [ ] Streak increments only on an assessment submission; best streak preserved.
- [ ] Daily keys granted once per day; a hint costs exactly one key; balance never negative.
- [ ] Weekly ranking shows display names only, minimum 2 assessments, correct tie-breaks.
- [ ] Payment record created, admin confirms, entitlement unlocks exactly one level.
- [ ] Expired entitlement downgrades to free tier with a renewal path (no data loss).
- [ ] Admin can create → draft → publish a topic and see it appear for students.
- [ ] Consultant sees only assigned students; report visible per its visibility setting.
- [ ] Director overview shows aggregates only and exports CSV.
- [ ] Support form creates a ticket; help page lists configured contact channels.

## 2. Access control

- [ ] Every protected API returns 401 unauthenticated and 403 for the wrong role (matrix test green).
- [ ] Student cannot read paid content without an entitlement (test asserts 403).
- [ ] Assessment payload contains no `isCorrect` or `explanation`.
- [ ] Consultant/director payloads contain no email, phone or password hash.
- [ ] Direct URL access to `/admin`, `/consultant`, `/director` by a student shows a clear denial screen.

## 3. Security

- [ ] Argon2id hashing in place; no plaintext or MD5/SHA-1 passwords anywhere.
- [ ] Cookies `HttpOnly`, `Secure`, `SameSite=Lax`; `Origin` checked on mutations.
- [ ] Rate limits active on login, register, reset, submit, hint, support, upload.
- [ ] Security headers set (CSP, nosniff, Referrer-Policy, Permissions-Policy, HSTS in production).
- [ ] Uploads allowlisted, size-capped, stored outside the web root, served as attachments.
- [ ] Rich text sanitised on write and on render.
- [ ] `npm audit --production` clean of high/critical issues.
- [ ] No secret in the client bundle; `.env` untracked; `.env.example` has empty values only.
- [ ] Audit log written for auth, payment, entitlement, publication, suspension and role changes.

## 4. Data

- [ ] Migrations applied to a fresh database without error; seed produces demonstration data only.
- [ ] Every demonstration record is flagged `DEMONSTRATION` and badged in the UI.
- [ ] No official exam paper, syllabus or answer is published without confirmed rights.
- [ ] Backup runs nightly; a restore into a scratch database succeeds and is recorded.
- [ ] Money stored as integers in XAF; totals reconcile with confirmed payments.

## 5. Accessibility and responsiveness

- [ ] axe-core: no critical or serious violations on Home, Subjects, Topic, Assessment, Result,
      Account, Admin dashboard, Help.
- [ ] Keyboard-only completion of: login, topic read, assessment submit, admin publish.
- [ ] Visible focus on every interactive element; dialogs trap and restore focus.
- [ ] Body text ≥ 16 px; contrast ≥ 4.5:1; status never conveyed by colour alone.
- [ ] No horizontal overflow at 360, 768, 1024, 1440 px.
- [ ] Text zoom 200% leaves content usable.
- [ ] `prefers-reduced-motion` respected.

## 6. Content

- [ ] Launch subjects populated with at least the agreed minimum topics each.
- [ ] Every assessment has questions with explanations; none published empty.
- [ ] Past-paper entries carry correct level/subject/year/session metadata.
- [ ] Exam Information page reviewed by the owner for accuracy and dated.
- [ ] Configurable placeholders (contact email, WhatsApp, social URLs) replaced with real values, or
      clearly shown as unavailable — never as working links.

## 7. Performance

- [ ] Home page first meaningful content ≤ 3 s on a throttled mid-range Android profile.
- [ ] Public-page JS ≤ 180 KB gzipped.
- [ ] ≤ 6 queries per page render; list endpoints paginated.
- [ ] Leaderboard and progress queries verified with `EXPLAIN` (indexes used).

## 8. Operations

- [ ] Staging and production environments configured; secrets set per environment.
- [ ] `/api/health` monitored; 5xx alert configured.
- [ ] Release procedure documented and rehearsed once (build → migrate → restart → smoke).
- [ ] Rollback procedure documented and rehearsed once.
- [ ] Admin account created with a strong unique password and 2FA-ready email.
- [ ] Support inbox monitored; response-time expectation published on the Help page.

## 9. Handover

- [ ] README covers install, env, migrations, seed, dev, build, deploy.
- [ ] `docs/api.md` matches the shipped routes.
- [ ] `.env.example` complete; no real credentials committed.
- [ ] VS Code workspace opens and runs with documented commands only.
- [ ] Owner can publish a topic and confirm a payment unaided (walkthrough recorded).
- [ ] Known limitations listed: payment not automatic, content volume, phase-2 features.

---

## Sign-off

| Area | Owner | Date | Result |
| --- | --- | --- | --- |
| Functional | | | |
| Access control | | | |
| Security | | | |
| Accessibility | | | |
| Content & rights | | | |
| Operations | | | |
