# Stride

**A health & fitness tracker with a conversational AI agent that writes to your log for you.**

Stride turns everyday sentences — *"150 g grilled chicken and a bowl of bulgur"*, *"add a run tomorrow at 07:00"* — into structured entries across nutrition, training, supplements, and calendar. It calculates your daily calorie target from your own body metrics and keeps it in sync as your weight changes.

Built end to end as a personal project: data model, API, auth, security hardening, UI, and the agent layer.

> **Note on the code:** the source repository is private. Happy to walk through the codebase or give access on request.

---

![Dashboard](screenshots/dashboard.png)

---

## What it does

**Automatic calorie targeting.** Daily targets are derived from height, age, sex, activity level, and goal using the Mifflin-St Jeor equation for BMR, scaled to TDEE. Targets recalculate as new weigh-ins arrive, with safety floors that flag when a goal drops below a healthy minimum or exceeds a safe weekly deficit. Any day's target can be overridden manually.

**Conversational logging.** The agent interprets natural language and calls typed tools to write real rows. It's deliberately conservative: it writes when quantity and action are unambiguous, asks a clarifying question when they aren't, and never writes on a pure question. Every write is reversible with a single tap.

**Supplements tied to training.** A supplement can be scheduled daily, weekly, or *per workout* — linked to a sport type. Log a weight session and the linked creatine automatically appears on that day's checklist. Nothing to remember.

**One dashboard.** Remaining calories, the day's plan, what's still to be taken, and today's training in a single view.

---

## The AI agent

The agent runs a manual tool-calling loop over five write tools and two read tools:

| Tool | Writes to |
| --- | --- |
| `log_food` | Nutrition log — estimates calories and macros itself |
| `log_workout` | Training log — derives calories burned from body weight × MET |
| `log_weight` | Weight tracking |
| `add_calendar_event` | Calendar — resolves *"tomorrow"*, *"tonight"* against the current date |
| `log_medication_taken` | Supplement checklist |
| `get_calorie_status` | *(read-only)* |
| `get_report_summary` | *(read-only)* |

**Provider-agnostic.** A neutral message/tool format sits behind two adapters — NVIDIA NIM (OpenAI-compatible) and Anthropic — so the underlying model is a one-line environment change. The two APIs disagree on how tool results are represented (Anthropic expects grouped `tool_result` blocks in a `user` turn; OpenAI uses a separate `tool` role), and the adapters reconcile that.

**Reasoning-model handling.** Reasoning tokens are billed against the output budget and vary widely — the same prompt measured anywhere from 528 to 1,885 completion tokens. Too tight a cap truncates the model mid-thought and returns empty content. The budget is sized for the worst case, and a truncated turn surfaces an actionable message instead of a blank reply.

![Agent](screenshots/agent.png)

---

## Screens

| Nutrition | Training |
| --- | --- |
| ![Nutrition](screenshots/nutrition.png) | ![Training](screenshots/workouts.png) |

| Weight trend | Calendar |
| --- | --- |
| ![Weight](screenshots/weight.png) | ![Calendar](screenshots/calendar.png) |

| Supplements | Profile & target |
| --- | --- |
| ![Supplements](screenshots/medications.png) | ![Profile](screenshots/profile.png) |

### Dark mode & mobile

| Dark | Mobile |
| --- | --- |
| ![Dark mode](screenshots/dashboard-dark.png) | <img src="screenshots/mobile-dashboard.png" width="300" alt="Mobile"> |

---

## Engineering notes

**Security.** Every record carries a `userId` and every mutation verifies ownership server-side. Findings addressed during a security pass:

- An IDOR where attaching a workout to a calendar event updated that event without checking who owned it.
- No throttling on authentication — added per-email login limits and per-IP registration limits.
- Missing security headers — added CSP, `X-Frame-Options`, `nosniff`, `Referrer-Policy`, `Permissions-Policy`, and HSTS; disabled framework disclosure.
- A high-severity transitive dependency advisory, resolved with a targeted override rather than the suggested major downgrade, after verifying the dependent only used the unaffected API surface.

**Correct dates across timezones.** Dates are stored at UTC midnight, but "today" is the user's *local* calendar day. Deriving it from `toISOString()` client-side silently queried the previous day between 00:00 and 03:00 in UTC+3 — entries written after midnight appeared to vanish. Both sides now agree on the local day.

**Multi-user from day one.** Though built for a single user, every table is user-scoped and the schema avoids SQLite-only constructs, so moving to Postgres is a driver and datasource change rather than a migration.

**Motion with restraint.** Scroll-linked parallax, spring reveals, an animated counter, and pointer-tracked card tilt — all disabled under `prefers-reduced-motion`.

---

## Stack

| | |
| --- | --- |
| **Framework** | Next.js 16 (App Router), React 19, TypeScript |
| **Styling** | Tailwind CSS v4, Framer Motion |
| **Data** | Prisma 7 — SQLite in development, Postgres-ready schema |
| **Auth** | NextAuth v5 — credentials, JWT sessions, bcrypt |
| **Validation** | Zod on every API boundary |
| **AI** | NVIDIA NIM (Nemotron) / Anthropic Claude — swappable |

---

<sub>Interface language is Turkish. Screenshots use demo data.</sub>
