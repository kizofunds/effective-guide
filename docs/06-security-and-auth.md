# GCE Success Hub — Security Rules & Authentication Rules

**Status:** Draft for approval · **Version:** 1.0

---

## Part A — Security rules

### A1. Non-negotiable rules

1. **Server is the only authority.** Every access decision (role, entitlement, subscription, ownership)
   is computed on the server for each request. Hidden buttons are UX, never security.
2. **No secret in the client.** Only `NEXT_PUBLIC_*` values reach the browser; nothing sensitive uses
   that prefix. No API keys in components, no database URL in the bundle.
3. **Validate everything inbound.** Zod schema per route; unknown fields rejected on mutations; string
   lengths, enums and ids checked before any query.
4. **Parameterised queries only.** All data access through Prisma; raw SQL requires review and `$queryRaw`
   with bound parameters.
5. **Least privilege by default.** New routes are protected unless explicitly marked public; new queries
   project only the fields the role needs.
6. **No PII in logs, URLs or analytics.** Student ids may appear; emails, phones, names and answers do not.
7. **Fail closed.** An error in an authorisation check denies the request (500/403), never allows it.
8. **Audit the consequential.** Auth events, payment decisions, entitlement changes, content publication,
   account suspension and role changes are written to `AuditLog`.

### A2. Data protection

- Passwords: Argon2id only. Never logged, never returned, never re-emailed.
- Session tokens: 256-bit random, stored hashed, `HttpOnly` + `Secure` + `SameSite=Lax`.
- Consultant/director payloads are projected: no email, phone, password hash or full legal name where a
  display name suffices.
- Uploads: type/size allowlist (PDF/PNG/JPEG ≤ 20 MB), stored outside the web root, served through an
  authenticated route with `Content-Disposition` set, never executed.
- Rich text from admins is sanitised server-side with a strict allowlist (no scripts, no event handlers,
  no `iframe`); students never submit HTML.
- Deletion: student accounts can be archived; learning records are retained for reporting but detached
  from login. A documented erasure path removes personal identifiers on request.

### A3. Transport and headers

- HTTPS only in production; HSTS `max-age=31536000; includeSubDomains`.
- CSP: `default-src 'self'`; `img-src 'self' data: https:`; no `unsafe-eval`; `frame-ancestors` limited to
  the configured preview origin in non-production.
- `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`,
  `Permissions-Policy` denying camera/microphone/geolocation.
- Cookies: no cross-site cookies; `Origin` header checked on every mutating request.

### A4. Abuse controls

| Action | Limit |
| --- | --- |
| Login | 5/min/IP, 10/hour/email, lockout 15 min after 10 failures |
| Register | 5/hour/IP |
| Password reset request | 3/hour/email |
| Assessment submit | 20/min/user; 3 attempts per assessment per day |
| Practice start | 60/hour/user |
| Hint spend | 10/min/user |
| Support ticket | 5/hour/IP |
| Upload | 20/day/user, 20 MB each |

Rate-limit state lives in Postgres for v1 (no extra infrastructure). Exceeding a limit returns 429 with a
plain-language message and a retry hint.

### A5. Content integrity

- Assessment questions returned without `isCorrect` or `explanation`.
- Scoring recomputed server-side from stored answers; the client's score is ignored.
- Answers revealed only after a submitted attempt, and only to the attempt's owner (or a consultant/admin
  with legitimate access).
- Every content item carries a provenance flag; `DEMONSTRATION` content is visibly badged in the UI.

### A6. Operational security

- Secrets per environment, never committed; `.env` in `.gitignore`, `.env.example` with empty values.
- Dependency audit (`npm audit --production`) in CI; no package added without a stated reason.
- Database backups encrypted at rest; restore drill monthly.
- Incident response: revoke sessions for the affected users, rotate `SESSION_SECRET`, publish a notice on
  the Help page, record the timeline in the audit log.

---

## Part B — Authentication and login rules

### B1. Accounts

| Rule | Detail |
| --- | --- |
| Identifier | Email, normalised (trimmed, lowercased), unique |
| Password | ≥ 10 characters, not in the common-password blocklist, no forced complexity rules, no periodic rotation |
| Hashing | Argon2id, memory 19456 KiB, time 2, parallelism 1 |
| Roles | One of `STUDENT`, `CONSULTANT`, `ADMIN`, `DIRECTOR`; assigned server-side only |
| Verification | Email token, 24-hour expiry, single use |
| Display name | Required, unique-ish, shown in rankings; never the legal name |

### B2. Login rules

1. Credentials verified server-side; constant-time comparison; identical error for unknown email and wrong
   password ("Email or password is incorrect").
2. Unverified email → sign-in allowed to a restricted state that can resend verification but cannot reach
   paid content.
3. Suspended account → blocked with a support path; all sessions invalidated at suspension.
4. Successful login creates a new session row; optional "remember me" extends to 30 days, otherwise 12 hours.
5. Redirect after login is role-based and always an internal, allowlisted path (no open redirect).
6. Logout deletes the session row and clears the cookie; other devices stay signed in unless
   "sign out everywhere" is used.

### B3. Session rules

- Rolling expiry 30 days (or 12 h without "remember me"), idle timeout 7 days.
- Password change, role change, suspension or manual revocation deletes **all** sessions for the user.
- Session tokens rotate on privilege change.
- Concurrent sessions allowed; the account page lists active sessions with device and last-seen time.

### B4. Password reset

1. Request → always the same response ("If that email exists, a reset link has been sent").
2. Token: 32 random bytes, stored hashed, 1-hour expiry, single use.
3. Completing the reset invalidates all sessions and requires re-login.
4. Reset links are never logged in production (development logs the link for local testing only).

### B5. Authorisation matrix

| Capability | Student | Consultant | Admin | Director |
| --- | --- | --- | --- | --- |
| Read own learning content (per entitlement) | ✅ | — | ✅ | — |
| Submit assessments | ✅ | — | — | — |
| Read another student's progress | ❌ | ✅ assigned only | ✅ | aggregate only |
| Manage academic content | ❌ | ❌ | ✅ | ❌ |
| Confirm payments / grant entitlements | ❌ | ❌ | ✅ | ❌ |
| Manage accounts, roles, suspension | ❌ | ❌ | ✅ | ❌ |
| Author consultant reports | ❌ | ✅ | ✅ | ❌ |
| View platform-wide metrics | ❌ | own cohort | ✅ | ✅ |
| Export data | ❌ | own cohort | ✅ | aggregates only |

Enforcement: `requireRole()` + `requireEntitlement()` + `assertOwnership()` on every protected handler,
with tests asserting 401/403 for each row above.
