# GCE Success Hub — Stage 3: UI/UX Design System

**Status:** Draft for approval · **Version:** 1.0

---

## 1. Design direction

**"Calm academic confidence."** Deep institutional blue carries the brand; a warm amber accent marks
achievement and payment actions; large neutral surfaces keep long study sessions comfortable. Nothing
decorative competes with content. Layout is a single reading column on mobile, a two-column study layout
on desktop, and dashboard grids for management roles.

### Brand tokens

| Token | Value | Use |
| --- | --- | --- |
| `--brand-900` | `#0B2A4A` | Headings on light, dark surfaces |
| `--brand-700` | `#124E86` | Primary buttons, active nav |
| `--brand-600` | `#1565B0` | Links, focus ring |
| `--brand-100` | `#E3EDF8` | Selected rows, subtle fills |
| `--brand-50` | `#F3F7FC` | Page background tint |
| `--accent-600` | `#C77A0A` | Streak flame, "Pay"/upgrade, achievements |
| `--accent-100` | `#FBEFD9` | Achievement chips |
| `--success-600` | `#16794C` | Passed, confirmed, ✅ |
| `--danger-600` | `#B42318` | Errors, failed, rejected |
| `--warn-600` | `#A15C07` | Pending, ⏳ in progress |
| `--ink-900` | `#101828` | Body text |
| `--ink-600` | `#475467` | Secondary text |
| `--ink-300` | `#98A2B3` | Disabled, meta |
| `--line` | `#E4E7EC` | Borders, dividers |
| `--surface` | `#FFFFFF` | Cards, sheets |

Contrast checked: `--ink-900` on `--surface` = 16.1:1; `--ink-600` on `--surface` = 7.6:1;
white on `--brand-700` = 7.4:1. Never place body text directly on a photo or gradient — use a scrim.

### Type scale (system fonts only, no webfont cost)

| Role | Size / line | Weight | Notes |
| --- | --- | --- | --- |
| Display | 40/48 → 32/40 mobile | 700 | Home hero only |
| H1 | 32/40 | 700 | Page title |
| H2 | 24/32 | 600 | Section |
| H3 | 19/28 | 600 | Card title, topic name |
| Body | 16/26 | 400 | Minimum body size; 17 px on lesson pages |
| Small | 14/22 | 400 | Meta, helper text |
| Caption | 13/18 | 500 | Badges, table headers (uppercase, +0.04em) |

Body text never below 16 px; lesson prose 17/28 for reading comfort.

### Space, radius, elevation

- Spacing scale: 4, 8, 12, 16, 24, 32, 48, 64.
- Radius: 8 (inputs, chips), 12 (cards), 16 (sheets, dialogs), 999 (pills).
- Elevation: `sm` 0 1px 2px rgba(16,24,40,.06); `md` 0 4px 12px rgba(16,24,40,.08); `lg` for dialogs.
- Grid: max content width 1200 px; 12 columns; gutters 16 (mobile) / 24 (tablet) / 32 (desktop).
- Breakpoints: `sm 640`, `md 768`, `lg 1024`, `xl 1280`.

---

## 2. Iconography

Library: **Lucide**, 20 px in navigation, 18 px inline, 24 px in empty states. Every icon has an
adjacent text label except purely decorative ones (`aria-hidden`). Emoji are allowed in motivational
copy only (streak flame, celebration), never as the only affordance.

| Concept | Lucide icon | Where |
| --- | --- | --- |
| Home | `home` | Main nav |
| Subjects | `book-open` | Main nav, subject cards |
| Past Papers | `file-text` | Main nav |
| Revision | `refresh-cw` | Main nav |
| Study Resources | `library` | Main nav |
| Exam Information | `megaphone` | Main nav |
| Student Account | `user` | Main nav |
| Help & Support | `life-buoy` | Main nav, footer |
| Learning goals | `target` | Subject/topic headers |
| Daily streak | `flame` | Student dashboard |
| Learning keys | `key-round` | Hints, dashboard |
| Ranking | `trophy` | Leaderboard |
| Performance | `bar-chart-3` | Records, dashboards |
| Payment | `credit-card` | Package, checkout |
| Notifications | `bell` | Header |
| Settings | `settings` | Account |
| Restricted access | `lock` | Locked topics/papers |
| Completed | `check-circle-2` | Topic status |
| In progress | `hourglass` | Topic status |
| Admin | `shield` | Admin nav |
| Consultant | `clipboard-check` | Consultant nav |
| Director | `layout-dashboard` | Director nav |

---

## 3. Component inventory

Every component ships with: default, hover, focus-visible, active, disabled, loading, error and empty
states as applicable.

**Primitives** — Button (primary / secondary / ghost / danger, 3 sizes, 44 px min touch height),
IconButton, Link, Badge, StatusPill (passed/failed/pending/locked), Card, Field (label + hint + error +
`aria-describedby`), Input, Select, Textarea, Checkbox, RadioGroup, Switch, Dialog, Sheet, Tabs,
Tooltip, Toast, Breadcrumb, Pagination, Progress (bar + ring), Skeleton, EmptyState, ErrorState,
Table (sortable, sticky header, scrolls horizontally inside its own container on mobile).

**Learning** — LevelCard, CategoryChips, SubjectCard (progress ring + topic count), TopicListItem
(status icon, title, lock reason), LessonViewer (prose, "mark as read", next), QuestionCard
(stem, options, immediate feedback, hint button showing key cost), AssessmentRunner (question
navigator, timer, flag-for-review, submit confirmation), ResultSummary (score ring, pass badge,
per-question review, next action), RecommendationCard.

**Engagement** — StreakCard (current + best + 7-day strip), KeyCounter (available/used today),
LeaderboardTable (rank, display name, passed, average), ProgressChart, AchievementChip.

**Dashboard** — StatCard (label, value, delta, icon), TrendChart (line/bar), DataTable (filters,
status pills, row actions), ActivityFeed, StudentRiskRow, ReportCard.

**Commerce** — PackageCard (level, price in XAF, what's included, CTA), AccessStatusBanner
("O/L package active until 14 Mar 2027" / "Locked — O/L package 3,000 XAF"), PaymentInstructions
(reference + steps + "not automatic yet" notice), PaymentStatusTimeline.

---

## 4. Page layouts

### Public shell (Home, Subjects, Past Papers, Revision, Resources, Exam Info, Help)
Header: brand + primary nav (desktop) + Sign in / Create account. Mobile: brand + menu button;
bottom navigation with 5 primary items (Home, Subjects, Revision, Account, Help). Footer: support
paths, social icons (or disabled placeholders), legal line.

**Home** — hero (headline, one-sentence promise, "Start with your level" CTA, level cards O/L 3,000 XAF
and A/L 5,000 XAF), "How learning works" 4-step strip, subject/category preview, sample free topic
card, streak/keys/ranking explainer, support CTA, footer.

**Subjects** — level tabs → category chips → subject grid. Each card: name, categories, topic count,
progress ring (students) or lock badge (visitors), "Open subject".

**Subject detail** — header with progress, ordered topic list (status icons), first-topic CTA,
package banner when locked.

**Topic / Lesson** — two-column on desktop (lesson body + sticky outline and progress), single column
mobile. Bottom bar: previous / mark complete / next lesson.

**Assessment** — focused mode: no global nav distraction, timer top-right, question navigator sheet on
mobile, explicit "Submit assessment" confirmation dialog summarising answered/unanswered.

**Result** — score ring, pass/fail, topic status change, per-question accordion with explanation,
"Next: …" primary action, "Retry" secondary.

**Student account** — tabs: Overview (streak, keys, rank, recommendations), Progress (subject/topic
table), Assessments (history), Access & payment (package status, expiry, payment instructions),
Settings (display name, password, notifications).

**Admin dashboard** — sidebar (Students, Academic structure, Content, Assessments, Packages & access,
Payments, Activity, Settings). Content screens are list + filter + edit dialog/panel with a publish
action and a provenance selector.

**Consultant dashboard** — assigned student list with risk pill, student detail (progress, assessment
history, notes), report composer.

**Director overview** — KPI row, participation trend, performance trend, access/revenue summary,
consultant reports list. Read-only, with an export to CSV.

---

## 5. Responsive behaviour

| Width | Navigation | Layout | Tables |
| --- | --- | --- | --- |
| < 640 | Bottom bar (5) + menu sheet | 1 column, 16 px gutters | Card list |
| 640–1023 | Top nav collapsed to menu | 1–2 columns | Horizontal scroll in container |
| ≥ 1024 | Full top nav + sidebar in dashboards | 2–3 columns, sticky outline | Full table |

Rules: no horizontal page scroll at any width; primary action reachable without scrolling on mobile;
sticky action bars respect safe-area insets; charts reflow and never shrink labels below 12 px.

---

## 6. Motion and feedback

- Durations 120–200 ms, `ease-out`; no parallax, no autoplay carousels.
- Topic completion: progress ring animates once to the new value.
- Streak increment: flame pulses once, plus a toast ("Streak: 5 days 🔥").
- Skeleton shimmer for lists; no layout shift on load.
- Respect `prefers-reduced-motion` — all non-essential motion disabled.

---

## 7. Accessibility checklist (per screen)

1. One `h1`; heading order unbroken.
2. Landmarks: `header`, `nav`, `main`, `footer`.
3. Focus visible on every interactive element; focus order follows visual order; dialogs trap focus and
   restore it on close.
4. All inputs have visible labels (placeholders are not labels).
5. Errors announced via `role="alert"`, tied with `aria-describedby`; success announced politely.
6. Icon-only buttons carry `aria-label`.
7. Colour is never the only signal — status always has icon + text.
8. Locked states explain the reason and the unlock path in text.
9. Timer in assessments is announced at 5 min and 1 min remaining, with an option to extend on request.
10. Text zoom to 200% keeps content usable; no fixed-height text containers.

---

## 8. Deliverable

`prototype/design-preview.html` — a self-contained interactive mockup of Home, Subjects, Lesson,
Student dashboard and Admin dashboard, using the tokens above. It is a **design artefact for approval**,
not the application; implementation begins only after approval.
