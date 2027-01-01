# GoCode — Algorithm Practice Platform (coding-dev-lab)

> A Vietnamese-language algorithm practice platform where users solve programming problems, submit code, and receive automated evaluation results via Judge0.

---

## Overview

GoCode is a full-stack algorithm practice platform for students. Users read problem statements, write code in a Monaco editor, submit solutions, and receive instant judging results from Judge0. The platform gamifies learning with streaks, heatmaps, and badges, and monetizes via a Premium/VIP subscription tier (Stripe).


**Demo:** [https://gocode.appofme.click](https://gocode.appofme.click) &nbsp;&nbsp;
**API documentation:** [https://api.gocode.appofme.click/api/docs](https://api.gocode.appofme.click/api/docs)


---

## Features

### Core Platform

- Problem library across 8 topics (Arrays & Pointers, Strings, Linked Lists, Stack & Queue, Trees & Graphs, Dynamic Programming, Sorting & Searching, Hashing & Sets)
- Code editor with Monaco Editor and syntax highlighting
- Instant judging via Judge0 (CPU 2s, RAM 128MB limits)
- Batch testing — submit up to 10 hidden tests at once with fail-fast polling
- Submission history (last 50 per problem)

### Gamification

- Streak system (consecutive days with activity, Vietnam timezone UTC+7)
- Activity heatmap (35-day visualization)
- 12 badges unlocked by streak length, problems solved, and difficulty milestones
- Solved & favorites (server-side storage, synced across devices)

### Authentication

- Email/password registration with email verification (24-hour token)
- Login with unverified email returns a distinct 401 (not generic bad-credentials) and the sign-in screen offers a resend-verification button (10s cooldown)
- Post-login redirect honors `?redirect_url=` (internal paths only, open-redirect filtered)
- Google OAuth 2.0 with PKCE S256
- JWT RS256 access tokens (15-min expiry) + refresh tokens (30-day, per-device rotation, max 10 sessions)
- Password reset via email (1-hour expiry)
- Timing attack prevention (dummy bcrypt hash for non-existent users)

### Premium/VIP

- 3 plans: 200 VND/day, 1,000 VND/month, 2,000 VND/year
- Stripe Checkout with VND currency
- Webhook idempotency via `StripeEvent` table
- Auto-downgrade on expiry (sweep every 60 minutes)
- VIP-only problems (per-problem flag)

#### Test cards (Stripe sandbox)

Payments run on Stripe's hosted Checkout page. In test mode (`STRIPE_SECRET_KEY=sk_test_…`, never a live key for testing), use these cards — any future expiry date, any CVC, any postal code:

| Card number | Result |
|---|---|
| `4242 4242 4242 4242` | Payment succeeds, VIP activates after webhook |
| `4000 0000 0000 3220` | 3D Secure challenge, then succeeds |
| `4000 0000 0000 9995` | Declined |

Local webhooks need forwarding to the BE (`stripe listen --forward-to localhost:4000/api/premium/webhook`) or VIP stays pending until the sweep/webhook arrives.

### Admin Dashboard

- 30-day analytics, online count, daily charts, top problems, recent logins by country
- User management (list, search by email/name/ID)
- Problem management (CRUD, publish/unpublish, VIP flag toggle)
- Submission review (view all submissions with source code)
- Q&A management (read questions, reply via email)

### Q&A Support

- Public submission (guests can submit questions, rate limited: 5/minute)
- Admin reply via Brevo SMTP with HTML template

### Analytics & Presence

- Page view tracking (fire-and-forget, IP hashed with salt)
- Login analytics (country detection via Vercel header or ip-api.com)
- Online presence (in-memory heartbeat with 45-second TTL)

---

## Screenshots

### App

| Landing | Problem list |
|---|---|
| ![Landing](docs/images/trang-chu.png) | ![Problem list](docs/images/danh-sach-bai.png) |

| Problem editor with AI assistant open | VIP locked problem |
|---|---|
| ![Problem editor with AI assistant open](docs/images/bai-tap-mon-code.png) | ![VIP locked problem](docs/images/bai-vip.png) |

| Google sign-in | Premium plans |
|---|---|
| ![Google sign-in](docs/images/dang-nhap-google.png) | ![Premium plans](docs/images/premium.png) |

| Streak & badges | Progress by topic |
|---|---|
| ![Streak and badges](docs/images/streak-va-huy-hieu.png) | ![Progress by topic](docs/images/tien-do-theo-chu-de.png) |

### Admin dashboard

| Dashboard | Problem management |
|---|---|
| ![Admin dashboard](docs/images/admin-dashboard.png) | ![Problem management](docs/images/admin-quan-ly-bai-tap.png) |

| Submissions review | Students |
|---|---|
| ![Submissions review](docs/images/admin-bai-nop.png) | ![Students](docs/images/admin-hoc-vien.png) |

| Q&A |
|---|
| ![Q&A](docs/images/admin-hoi-dap.png) |

---

## Tech Stack

### Frontend

- **Framework:** Next.js 16.3 (App Router) + React 19.2
- **Language:** TypeScript
- **UI Library:** shadcn/ui, Tailwind CSS 4, lucide-react
- **State Management:** SWR 2 (data fetching)
- **Code Editor:** Monaco Editor (@monaco-editor/react)
- **3D/Graphics:** Three.js, @react-three/fiber, @react-three/drei
- **Animation:** Framer Motion 13, GSAP 3

### Backend

- **Framework:** NestJS 12 (ESM)
- **Language:** TypeScript
- **ORM:** Prisma 7
- **Authentication:** jose (JWT RS256), bcryptjs
- **Validation:** class-validator, class-transformer
- **Code Execution:** Judge0 (self-hosted Docker)
- **Payments:** Stripe 18
- **Email:** Nodemailer 10 (Brevo SMTP)
- **Caching:** @nestjs/cache-manager (in-memory)
- **Rate Limiting:** Custom ThrottleGuard (in-memory, per-IP per-route)

### Database

- **Database:** PostgreSQL (Neon Postgres serverless)

### Infrastructure

- **Package Manager:** pnpm 10.15 (3 independent installs — root, `be`, `FE`, `admin` — no workspace file)
- **Deployment:** Vercel (3 separate projects: FE, Admin, BE)
- **Containerization:** Docker Compose (PostgreSQL + Judge0 + Mailpit)
- **Testing:** Vitest 4, Supertest, Playwright 1.63, Mailpit (local SMTP catcher), k6
- **Linting:** oxlint

---

## Architecture

```mermaid
flowchart LR
    User[User] -->|HTTPS| FE[Next.js Frontend]
    Admin[Admin] -->|HTTPS| AdminPanel[Admin Dashboard]
    FE -->|REST API| BE[NestJS Backend]
    AdminPanel -->|BFF Proxy| BE
    BE -->|Prisma| PostgreSQL[(PostgreSQL)]
    BE -->|HTTP| Judge0[Judge0 Code Execution]
    BE -->|Stripe API| Stripe[Stripe]
    BE -->|SMTP| Brevo[Brevo SMTP]
    BE -->|In-Memory| Cache[Cache Manager]
```

The application is a monorepo with three deployable applications: Frontend (FE), Admin Dashboard, and Backend (BE).

---

## Request Flow

### Authentication Flow

```text
User
  ↓
POST /api/auth/login
  ↓
AuthController
  ↓
AuthService.login()
  ↓
DatabaseService (Prisma) → PostgreSQL
  ↓
bcryptjs.compare()
  ↓
Unverified email → 401 distinct message (resend link offered)
Verified → Generate JWT RS256 access token (15 min)
  ↓
Generate refresh token (30 days, hashed)
  ↓
Set httpOnly + Secure + SameSite=None cookies
  ↓
Client → redirect to `?redirect_url=` (default `/`)
```

### Code Submission Flow

```text
User
  ↓
POST /api/problems/:slug/submit
  ↓
AuthGuard (JWT verification)
  ↓
ProblemController.submit()
  ↓
ProblemService.submit()
  ↓
Judge0Service.submit()
  ↓
POST /submissions (Judge0 API)
  ↓
Poll GET /submissions/:token
  ↓
Normalize output (CRLF→LF, trim)
  ↓
Compare with expected output
  ↓
Save Submission to PostgreSQL
  ↓
Return result to client
```

---

## Backend Architecture

The backend follows NestJS modular architecture:

```text
Controller (REST API)
    ↓
Guard (AuthGuard, ThrottleGuard)
    ↓
Service (Business Logic)
    ↓
Repository / Prisma (Data Access)
    ↓
Database (PostgreSQL)
```

### Modules

- `auth` — Authentication (JWT, OAuth, tokens, refresh rotation)
- `judge0` — Code execution service (submit, poll, batch)
- `problems` — Problem management (CRUD, VIP policy, caching)
- `submissions` — Submission history and judging
- `progress` — Streaks, badges, heatmap
- `premium` — Stripe payments and VIP management
- `admin` — Admin panel API
- `qna` — Q&A support
- `views` — Page view analytics
- `presence` — Online user tracking
- `activity` — Daily activity tracking
- `database` — Prisma database service
- `common` — Throttle guard, cache config, geo utilities

---

## Database Design

```mermaid
erDiagram
    USER ||--o{ USER_TOKEN : has
    USER ||--o{ USER_ACCOUNT : has
    USER ||--o{ ACTIVITY_DAY : has
    USER ||--o{ SOLVED_PROBLEM : solves
    USER ||--o{ FAVORITE_PROBLEM : favorites
    USER ||--o{ USER_BADGE : earns
    USER ||--o{ SUBMISSION : submits
    USER ||--o{ PAGE_VIEW : generates
    USER ||--o{ LOGIN_EVENT : triggers

    USER {
        string id PK
        string email UK
        string role
        datetime vipExpiresAt
        string premiumPlan
        string stripeSubscriptionId
        string avatarUrl
        string passwordHash
        datetime emailVerifiedAt
    }
    USER_TOKEN {
        string id PK
        string userId FK
        string type
        string tokenHash
        string prevTokenHash
        datetime expiresAt
        datetime usedAt
    }
    USER_ACCOUNT {
        string id PK
        string userId FK
        string provider
        string providerUserId
    }
    PROBLEM {
        string id PK
        string slug UK
        string title
        string difficulty
        string topic
        string status
        boolean isVip
        string description
        json tests
        json hiddenTests
        json starterCodes
        int timeLimit
        int memoryLimit
    }
    SUBMISSION {
        string id PK
        string userId FK
        string problemSlug FK
        int languageId
        string sourceCode
        string status
        boolean passed
        int passedCount
        int totalCount
        float time
        float memory
    }
    SOLVED_PROBLEM {
        string id PK
        string userId FK
        string slug FK
        string difficulty
        datetime solvedAt
    }
    FAVORITE_PROBLEM {
        string id PK
        string userId FK
        string slug FK
    }
    USER_BADGE {
        string id PK
        string userId FK
        string badgeId
        datetime unlockedAt
    }
    ACTIVITY_DAY {
        string id PK
        string userId FK
        date date
        int count
    }
    PAGE_VIEW {
        string id PK
        string userId FK
        string visitorId
        string ipHash
        string country
        string path
    }
    LOGIN_EVENT {
        string id PK
        string userId FK
        string ipHash
        string country
    }
    QNA_QUESTION {
        string id PK
        string userId FK
        string name
        string email
        string question
    }
    STRIPE_EVENT {
        string eventId PK
        string type
    }
```

---

### Authentication (`/api/auth`)

| Method | Endpoint                   | Auth   | Description                   |
| ------ | -------------------------- | ------ | ----------------------------- |
| POST   | `/register`              | Public | Register (20/hr limit)        |
| POST   | `/login`                 | Public | Login (30/15min limit)        |
| POST   | `/refresh`               | Cookie | Refresh session (100/min)     |
| POST   | `/logout`                | Cookie | Logout current device         |
| POST   | `/logout-all`            | JWT    | Logout all devices            |
| POST   | `/forgot-password`       | Public | Request reset (20/hr)         |
| POST   | `/resend-verification`   | Public | Resend verification (20/hr)   |
| POST   | `/reset-password`        | Public | Reset with token (20/hr)      |
| GET    | `/verify?token=`         | Public | Verify email (20/min)         |
| GET    | `/me`                    | JWT    | Current user                  |
| GET    | `/oauth/google/start`    | Public | Start Google OAuth (20/hr)    |
| GET    | `/oauth/google/callback` | Public | Google OAuth callback (20/hr) |

### Problems (`/api/problems`)

| Method | Endpoint          | Auth     | Description                |
| ------ | ----------------- | -------- | -------------------------- |
| GET    | `/`             | Optional | List published problems    |
| GET    | `/:slug`        | Optional | Problem detail (VIP-gated) |
| POST   | `/:slug/submit` | JWT      | Submit solution (10/min)   |

### Submissions (`/api/submissions`, `/api/history`)

| Method | Endpoint                           | Auth | Description                       |
| ------ | ---------------------------------- | ---- | --------------------------------- |
| POST   | `/api/submissions`               | JWT  | Single submission (20/min)        |
| POST   | `/api/submissions/batch`         | JWT  | Batch submit (20/min)             |
| GET    | `/api/submissions/batch?tokens=` | JWT  | Poll batch (100/min)              |
| GET    | `/api/submissions/:token`        | JWT  | Get submission result             |
| GET    | `/api/history`                   | JWT  | User submission history           |
| POST   | `/api/history`                   | JWT  | Create submission record (30/min) |

### Progress (`/api/progress`)

| Method | Endpoint             | Auth | Description                     |
| ------ | -------------------- | ---- | ------------------------------- |
| GET    | `/dashboard`       | JWT  | Streak, heatmap, badges, solved |
| GET    | `/solved`          | JWT  | Solved problems                 |
| GET    | `/badges`          | JWT  | Badge list                      |
| POST   | `/solve`           | JWT  | Mark problem solved             |
| GET    | `/favorites`       | JWT  | Favorite problems               |
| POST   | `/favorites`       | JWT  | Add favorite                    |
| DELETE | `/favorites/:slug` | JWT  | Remove favorite                 |

### Premium (`/api/premium`)

| Method | Endpoint           | Auth   | Description                 |
| ------ | ------------------ | ------ | --------------------------- |
| POST   | `/checkout`      | JWT    | Create Stripe checkout      |
| GET    | `/status`        | JWT    | VIP status                  |
| POST   | `/grant-vip`     | Admin  | Grant VIP to user           |
| POST   | `/cancel-vip`    | Admin  | Cancel VIP                  |
| POST   | `/webhook`       | Stripe | Stripe webhook              |
| POST   | `/check-expired` | JWT    | Check/downgrade expired VIP |

### Admin (`/api/admin`)

| Method | Endpoint                      | Auth   | Description                   |
| ------ | ----------------------------- | ------ | ----------------------------- |
| POST   | `/login`                    | Public | Admin login (5/min)           |
| POST   | `/refresh`                  | Cookie | Refresh admin token (100/min) |
| POST   | `/logout`                   | Cookie | Admin logout                  |
| GET    | `/me`                       | Admin  | Current admin                 |
| GET    | `/stats`                    | Admin  | Dashboard stats               |
| GET    | `/analytics/views`          | Admin  | View analytics                |
| GET    | `/analytics/views/recent`   | Admin  | Recent views                  |
| GET    | `/analytics/logins`         | Admin  | Login analytics               |
| GET    | `/qna`                      | Admin  | List Q&A                      |
| DELETE | `/qna/:id`                  | Admin  | Delete Q&A                    |
| POST   | `/qna/:id/reply`            | Admin  | Reply via email               |
| GET    | `/users`                    | Admin  | List users                    |
| GET    | `/submissions`              | Admin  | List submissions              |
| GET    | `/problems`                 | Admin  | List all problems             |
| GET    | `/problems/:slug`           | Admin  | Problem detail                |
| POST   | `/problems`                 | Admin  | Create problem                |
| PUT    | `/problems/:slug`           | Admin  | Update problem                |
| DELETE | `/problems/:slug`           | Admin  | Delete problem                |
| POST   | `/problems/:slug/approve`   | Admin  | Publish problem               |
| POST   | `/problems/:slug/unpublish` | Admin  | Unpublish problem             |
| PATCH  | `/problems/:slug/vip`       | Admin  | Toggle VIP flag               |

### Other

| Method | Endpoint                    | Auth   | Description              |
| ------ | --------------------------- | ------ | ------------------------ |
| GET    | `/api/presence/online`    | Public | Online count             |
| POST   | `/api/presence/heartbeat` | Public | Heartbeat                |
| POST   | `/api/views/track`        | Public | Track page view (30/min) |
| POST   | `/api/qna`                | Public | Submit question (5/min)  |
| POST   | `/api/activity/login`     | JWT    | Record login             |
| POST   | `/api/activity/run`       | JWT    | Record run               |
| GET    | `/api/activity/me`        | JWT    | Activity map             |

---

## Authentication & Authorization

```text
User
  ↓
POST /api/auth/login
  ↓
AuthController
  ↓
AuthService.login()
  ↓
DatabaseService (Prisma) → PostgreSQL
  ↓
bcryptjs.compare()
  ↓
Unverified email → 401 distinct message (resend link offered)
Verified → Generate JWT RS256 access token (15 min)
  ↓
Generate refresh token (30 days, hashed)
  ↓
Set httpOnly + Secure + SameSite=None cookies
  ↓
Client → redirect to `?redirect_url=` (default `/`)
```

- **Access Tokens:** JWT RS256, 15-minute expiry, `httpOnly` + `Secure` + `SameSite=None` cookies
- **Refresh Tokens:** 30-day expiry, per-device rotation, max 10 concurrent sessions, 30-second rotation grace period
- **OAuth:** Google OAuth 2.0 with PKCE S256, state stored hashed in DB
- **Unverified login:** distinct 401 message (FE shows resend-verification button), never the generic bad-credentials message
- **Timing Attack Prevention:** `burnCompare` with dummy bcrypt hash for non-existent users
- **Login CSRF Protection:** `g_oauth_state` cookie bound to browser
- **Account Linking:** Google accounts matched by `sub` (not email), with conflict detection
- **Admin Auth:** Separate RS256 JWT with 30-min access + 7-day refresh, separate cookie namespace

---

## Important Technical Decisions

### Why Judge0 for Code Execution?

**Problem:** Executing untrusted user code safely requires isolation, resource limits, and multi-language support.

**Decision:** Use Judge0 (self-hosted Docker) as the code execution engine.

**Reason:** Judge0 provides sandboxed execution, supports 60+ languages, and offers configurable CPU/memory limits via a simple HTTP API.

**Trade-off:** Requires self-hosting and monitoring the Judge0 service separately.

### Why In-Memory Caching?

**Problem:** Frequently accessed problem lists and details can increase database load.

**Decision:** Use `@nestjs/cache-manager` with in-memory store and TTL-based invalidation.

**Reason:** Reduces repeated database queries for read-heavy endpoints with configurable TTL (list: 60s, detail: 5min).

**Trade-off:** Cache is not shared across multiple instances; invalidation is local to each instance.

### Why Stripe Webhook Idempotency?

**Problem:** Stripe may deliver the same webhook event multiple times, causing duplicate processing.

**Decision:** Store Stripe event IDs as primary keys in the `StripeEvent` table.

**Reason:** Duplicate events are rejected at the database level, ensuring idempotent processing.

**Trade-off:** Requires an extra database table and lookup on each webhook.

---

## Error Handling & Validation

- **Input Validation:** `class-validator` + `class-transformer` with `ValidationPipe` (whitelist mode)
- **Rate Limiting:** Custom `ThrottleGuard` (in-memory, per-IP per-route)
- **Error Response:** Standard HTTP status codes with error messages
- **Timing Attack Prevention:** Dummy bcrypt hash comparison for non-existent users

---

## Testing

Four layers, each with its own config, command, and database — they never share state:

- **BE unit (752 tests, 45 files):** `pnpm --dir be test` — services against a hand-rolled fake DB, controllers with stubbed services, pure-function specs. Fast (~20s), no infrastructure needed. `pnpm --dir be test:cov` enforces coverage gates (lines 80 / branches 75).
- **BE integration (45 tests: auth 8 + submissions 10 + vip 9 + progress 8 + oauth 10, growing per module):** `pnpm --dir be test:integration` — real services + real Postgres + real SMTP (Mailpit). Needs a migrated test DB and Mailpit running (see Docker section). The mail path is never stubbed: verification tokens are read from mails Mailpit actually catches. Judge0 is the only stub, at the `fetch` boundary (real HTTP shape, base64 verdicts).
- **BE API e2e (136 tests):** `pnpm --dir be test:e2e` — real Nest app over real HTTP (Supertest) against Postgres. `guard-e2e-db.mjs` refuses to run against Neon production.
- **FE unit (308 tests, 17 files):** `pnpm --dir FE test` — pure-TS lib tests (auth error mapping, cooldowns, URL builders).
- **Playwright (52 tests, 5 files):** `pnpm test:e2e` (repo root) — real Chromium against real FE (:3000) + real BE (:4000) + Postgres + Judge0. Covers smoke, full user flow, VIP gating, account menu, header wrapping.
- **Load (2 k6 scenarios):** `be/tests/performance/judge0-load-test.js`, `problems-load-test.js` — manual runs when needed, not in CI.

### Test Statistics

| Suite | Spec files | Tests | Infra needed | Runs in CI |
|---|---|---|---|---|
| BE unit | 45 | 752 | none | ✅ Backend checks (+coverage gates lines 80 / branches 75, currently 87.1 / 76.6) |
| BE integration | 5 (+2 helpers) | 45 | test Postgres + Mailpit | ✅ Backend checks |
| BE API e2e | 1 | 136 | test Postgres | ✅ Backend checks |
| FE unit | 17 | 308 | none | ✅ Frontend checks |
| Playwright | 5 | 52 | FE + BE + Postgres + Judge0 | ✅ Playwright e2e |
| k6 load | 2 scripts | 2 scenarios | staging env | ❌ manual |
| **Total automated** | — | **1293** | — | — |

```bash
# All DB-backed suites share ONE test database (never the dev/Neon DB).
# Create it once on the compose Postgres, then migrate it:
docker compose exec postgres psql -U postgres -c "CREATE DATABASE gocode_test;"
# Set BOTH vars to the same URL: `prisma migrate deploy` reads
# DATABASE_TEST_URL (prisma7.config.ts) while seeds and test DB clients read
# DATABASE_URL — mismatched vars mean app and tests talk to two different
# databases (same failure class as the CI "two-DB" red runs).
export DATABASE_URL=postgresql://postgres:postgres@localhost:5432/gocode_test
export DATABASE_TEST_URL=$DATABASE_URL
pnpm --dir be exec prisma migrate deploy

# BE unit + coverage gates (no infra needed)
pnpm --dir be test
pnpm --dir be test:cov

# BE integration (needs Mailpit too — started by compose below;
# MAILPIT_URL defaults to http://localhost:8025)
pnpm --dir be test:integration

# BE API e2e (same DATABASE_URL as above; guard-e2e-db.mjs refuses Neon;
# problem catalog self-seeds in beforeAll)
pnpm --dir be test:e2e

# FE unit
pnpm --dir FE test

# Playwright (needs BE :4000 + FE auto-started + seeded problems AND seed-users
# in the DB the BE serves)
pnpm test:e2e
```

---

## Security

- **Trivy gate (CI `trivy` job):** `fs` scan over every lockfile on each push/PR. Fails on HIGH/CRITICAL **with a fix available** (`ignore-unfixed: true` — a CVE with no fix can't be acted on; failing on it only teaches the team to ignore red CI).
- **Dependabot security updates** stay enabled at repo level (PRs that patch a CVE). Scheduled version-bump PRs are disabled — they produced failing noise instead of fixes.
- **Overrides live in `be/pnpm-workspace.yaml` (`overrides`)**, each documented for removal at Prisma 8. No `.trivyignore` baseline: every current HIGH/CRITICAL has a real fix, so nothing is waived.

### Dependency CVEs fixed (2026-10-13, commit `dc7ee3b`)

24 findings across 4 lockfiles (+ 2 phantom `package-lock.json` ghosts, deleted — the repo is pnpm-only) → **0**. Nine unique CVEs, three of them CRITICAL:

| CVE | Severity | Package (via) | Fix | How fixed |
|---|---|---|---|---|
| GHSA-vcvr-r3jv-pc5j — Next.js RCE (`next/og` ImageResponse) | CRITICAL | `next` 16.3.4 / 16.3.5 | 16.3.8 | direct bump (FE + admin) |
| CVE-2026-94483 — Next.js SSRF (Image) | HIGH | `next` | 16.3.8 | same bump |
| CVE-2026-90711 — proxy-addr IP spoofing | CRITICAL | `proxy-addr` 2.0.7 (via express) | 2.0.8 | `pnpm update` (FE) |
| CVE-2026-102422 — shell-quote command execution | CRITICAL | `shell-quote` 1.10.0 (via react-devtools-core) | 1.12.0 | `pnpm update` (FE) |
| GHSA-wq5f-xc86-pv6w — sharp/librsvg | HIGH | `sharp` 0.35.4 (via next) | 0.35.5 | `pnpm update` (FE + admin) |
| CVE-2026-93749 — source-map-js DoS | HIGH | `source-map-js` 1.2.1 | 1.2.2 | `pnpm update` (FE + admin) |
| CVE-2026-104850 — MCP client | HIGH | `@modelcontextprotocol/sdk` 1.30.0 (via shadcn CLI) | 1.32.1 | `pnpm update` (FE + admin) |
| CVE-2026-40345 — deepmerge-ts stack exhaustion | HIGH | `deepmerge-ts` 7.1.5 (via `@prisma/config`) | 8.0.0 | `pnpm.overrides` — 7.10.0 is the newest Prisma v7, no compatible path |
| GHSA-3f6p-5ww8-9rcr — mysql2 auth-plugin downgrade | HIGH | `mysql2` 3.15.3 (via `prisma` CLI/Studio) | 3.22.0 | same overrides block, same reason |

Side effect worth knowing: the proxy-addr fix normalizes IPv4-mapped IPv6 (`::ffff:127.0.0.1` → `127.0.0.1`), so `be/src/proxy.spec.ts` CONTROL now asserts the normalized form. Intent unchanged — still socket IP, XFF still ignored.

### Dependency CVE fixed (2026-11-21)

The scheduled Trivy run went red after the Prisma v7 bump: `@prisma/config` pins `effect` 3.20.0.

| CVE | Severity | Package (via) | Fix | How fixed |
|---|---|---|---|---|
| CVE-2026-121707 — Effect ReDoS in `Schema.TemplateLiteral` | HIGH | `effect` 3.20.0 (via `@prisma/config`) | 3.22.1 | `pnpm.overrides` in `be/pnpm-workspace.yaml` — Prisma 7.10.1 (newest v7) still pins 3.20.0, no upstream path |

### Dependency CVEs fixed (2026-12-02)

Two new advisories landed in the scheduled Trivy scan. Both live in tooling paths, but the fix versions are semver-compatible, so scoped overrides are safe:

| CVE | Severity | Package (via) | Fix | How fixed |
|---|---|---|---|---|
| CVE-2026-137199 — cross-spawn command injection on Windows | CRITICAL | `cross-spawn` 7.0.6 (via `execa`, `cross-env`, `eslint`, `@modelcontextprotocol/sdk`, `foreground-child`) | 7.1.0 | `pnpm.overrides` in FE/admin/be `pnpm-workspace.yaml` → 7.1.2 |
| CVE-2026-140009 — ws memory-exhaustion DoS via automatic pong | HIGH | `ws` 7.5.13 (via react-native/metro, `react-devtools-core`) | 7.5.14 | same overrides, FE only → 7.5.14 |

Separately, `next build` now exits non-zero on the Next.js 16.4.2 security advisory (it prints an upgrade reminder and fails), so FE and admin moved to `next` 16.4.6. `next` is pinned exactly in both apps; this stays inside the same minor.

### Dependency CVE fixed (2026-12-08)

The scheduled Trivy run flagged the DOMPurify pin itself: the version added in PR #33 became vulnerable.

| CVE | Severity | Package (via) | Fix | How fixed |
|---|---|---|---|---|
| CVE-2026-144292 — DOMPurify XSS sanitizer bypass | HIGH | `dompurify` 3.4.17 (via `monaco-editor`) | 3.5.0 | `pnpm.overrides` in `FE/pnpm-workspace.yaml` → 3.5.1 |

### Dependency CVEs fixed (2026-12-25)

Two new HIGH advisories landed in the backend lockfile. One has an upstream fix, the other still needs the override:

| CVE | Severity | Package (via) | Fix | How fixed |
|---|---|---|---|---|
| CVE-2026-144776 — es-toolkit code injection via crafted string template input | HIGH | `es-toolkit` 1.52.0 (via `@nestjs/config`, `@nestjs/swagger`) | 1.53.1 | bumped `@nestjs/config` 12.0.1 → 12.1.2 and `@nestjs/swagger` 12.0.2 → 12.2.0 (inside existing `^` ranges); both pin `es-toolkit` 1.53.2 |
| CVE-2026-139877 — mysql2 SQL injection under `NO_BACKSLASH_ESCAPES` | HIGH | `mysql2` 3.24.6 (via `prisma` CLI) | 3.25.0 | updated existing `pnpm.overrides` in `be/pnpm-workspace.yaml` (`mysql2@<3.25.0` → 3.27.0); Prisma 7.10.1 still pins 3.24.4, no upstream path |

### Dependency CVEs fixed (2027-01-02)

Four new HIGH advisories landed in the FE lockfile, all in `ws` again — the 7.5.14 version added by PR #52 became vulnerable.

| CVE | Severity | Package (via) | Fix | How fixed |
|---|---|---|---|---|
| CVE-2026-162250, CVE-2026-162251, CVE-2026-162252, CVE-2026-162253 — ws WebSocket client/server | HIGH (4x) | `ws` 7.5.14 (via react-native/metro, `react-devtools-core`) | 7.5.16 | widened existing `pnpm.overrides` in `FE/pnpm-workspace.yaml` (`ws@<7.5.16` → 7.5.16); 7.5.16 covers all four fix floors |

### Production hardening (Oracle Cloud VPS)

CI scanning (Trivy) covers **code dependencies pre-merge**; the running VPS needs its own layer. Threat → remediation mapping for this project's production box:

| Threat | Remediation in place |
|---|---|
| Judge0 exposed publicly (anyone burns your CPU grading their code) | nginx reverse proxy in front of Judge0 `:2358`; firewall/security list blocks direct port access — only 80/443 reach the VPS. BE sends `JUDGE0_API_TOKEN` as `X-Auth-Token` (`be/src/judge0/judge0.service.ts:144`), nginx rejects requests without it. ⚠️ Empty token = fail-open public Judge0 (by design, for local dev) — production must always set it |
| Traffic sniffing / credential theft on login, Stripe, JWT cookies | TLS terminates at nginx, certificates from Let's Encrypt (certbot + auto-renew). HTTP → HTTPS redirect; HSTS after confirming renewals are stable |
| Unknown open ports / outdated host services / weak TLS config | Periodic **OpenVAS** scans against the VPS. Findings flow back as work items: fix → commit → Trivy gate + full CI must stay green |
| New CVEs in dependencies after deploy | Trivy CI gate (above) blocks merging new vulnerable deps; Dependabot security updates propose patches for newly published CVEs |

Example nginx guard for Judge0 (adapt hostnames — this is a template, not the live config):

```nginx
# Only loopback/upstream may talk to Judge0 directly; everyone else goes
# through this proxy, which demands the shared token.
server {
  listen 443 ssl;
  server_name judge0.example.com;

  ssl_certificate     /etc/letsencrypt/live/judge0.example.com/fullchain.pem;
  ssl_certificate_key /etc/letsencrypt/live/judge0.example.com/privkey.pem;

  location / {
    if ($http_x_auth_token != "replace-me-with-JUDGE0_API_TOKEN") { return 403; }
    proxy_pass http://127.0.0.1:2358;
    proxy_set_header Host $host;
  }
}
```

Operational checklist after each OpenVAS run: close what shouldn't listen, upgrade what the scan flags, re-scan to confirm, record residual risk with a review date (same discipline as the `.trivyignore`-free policy above — accepted risks are written down, never silent).

---

## Docker / Local Development

### Prerequisites

- Node.js 18+
- pnpm 10+
- Docker (provides PostgreSQL + Judge0 + Mailpit via compose — no local Postgres needed)

### Setup

```bash
git clone https://github.com/longdrache/coding-dev-lab.git
cd coding-dev-lab

# Install dependencies
pnpm --dir be install
pnpm --dir FE install
pnpm --dir admin install

# Configure environment
cp be/.env.example be/.env
cp FE/.env.example FE/.env
cp admin/.env.example admin/.env

# Start infrastructure: PostgreSQL (:5432, db `gocode`) + Judge0 (:2358)
# + Mailpit (SMTP :1025, UI :8025)
cd be
docker compose up -d

# Migrate + seed the APP database (compose Postgres, db `gocode`).
# DATABASE_URL is pinned inline so seeds never follow be/.env (which points to Neon).
export APP_DB=postgresql://postgres:postgres@localhost:5432/gocode
DATABASE_URL=$APP_DB pnpm --dir be exec prisma migrate deploy
DATABASE_URL=$APP_DB pnpm --dir be exec node scripts/seed-problems.ts
DATABASE_URL=$APP_DB pnpm --dir be exec node scripts/seed-users.ts   # user/vip@gocode.local — needed for local Playwright sign-in

# Start development servers
cd ..
pnpm dev              # BE + FE
pnpm dev-admin         # BE + FE + Admin
```

The apps will be available at:

- **Frontend:** http://localhost:3000
- **Admin:** http://localhost:3001
- **Backend API:** http://localhost:4000

---

## Environment Variables

### Backend (`be/.env`)

| Variable                                                                  | Required | Description                                        |
| ------------------------------------------------------------------------- | -------- | -------------------------------------------------- |
| `PORT`                                                                  | No       | Server port (default: 4000)                        |
| `DATABASE_URL`                                                          | Yes      | PostgreSQL connection string (pooled)              |
| `DATABASE_URL_UNPOOLED`                                                 | No       | Direct connection (bypasses Neon pooler)           |
| `STRIPE_SECRET_KEY`                                                     | Yes      | Stripe secret key                                  |
| `STRIPE_WEBHOOK_SECRET`                                                 | Yes      | Stripe webhook signature verification              |
| `FRONTEND_URL`                                                          | Yes      | Frontend origin for CORS and email links           |
| `JUDGE0_URL`                                                            | Yes      | Judge0 base URL (code default `http://localhost:2358`; compose sets `http://judge0-server:2358`) |
| `JUDGE0_API_TOKEN`                                                      | Yes      | Auth token for Judge0 reverse proxy                |
| `SMTP_USER` / `SMTP_PASS` / `MAIL_FROM`                             | No       | Brevo SMTP credentials (SMTP key is `xsmtpsib-…`, not API key) |
| `SMTP_HOST` / `SMTP_PORT`                                               | No       | Override SMTP target for local Mailpit (`localhost`/`1025`); unset = Brevo production |
| `ADMIN_EMAIL` / `ADMIN_PASSWORD` / `ADMIN_PASSWORD_HASH`            | Yes      | Admin login credentials                            |
| `ADMIN_JWT_PRIVATE_KEY` / `ADMIN_JWT_PUBLIC_KEY`                      | Yes      | RSA key pair for admin JWT (RS256)                 |
| `JWT_SECRET`                                                            | No       | Legacy HS256 fallback                              |
| `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` / `GOOGLE_REDIRECT_URI` | Yes      | Google OAuth credentials                           |
| `IP_HASH_SALT`                                                          | No       | Salt for IP hashing (privacy)                      |
| `DISABLE_RATE_LIMIT`                                                    | No       | Set to`1` to disable rate limiting               |
| `DISABLE_OAUTH_STATE_SWEEP`                                             | No       | Set to`1` to disable OAuth state cleanup         |
| `DISABLE_PREMIUM_SWEEP`                                                 | No       | Set to`1` to disable VIP expiry sweep            |

### Frontend (`FE/.env`)

| Variable                       | Description                                     |
| ------------------------------ | ----------------------------------------------- |
| `NEXT_PUBLIC_API_URL`        | Backend URL (default:`http://localhost:4000`) |
| `NEXT_PUBLIC_CHECKOUT_HOSTS` | Trusted payment hostnames (comma-separated)     |

### Admin (`admin/.env`)

| Variable                 | Description                                  |
| ------------------------ | -------------------------------------------- |
| `BE_API_URL`           | Backend URL for BFF proxy (server-side)      |
| `NEXT_PUBLIC_API_URL`  | Fallback when`BE_API_URL` is missing       |
| `JWT_SECRET`           | HS256 fallback (dev only)                    |
| `ADMIN_JWT_PUBLIC_KEY` | RSA public key for admin cookie verification |

---

## Project Structure

```
coding-dev-lab/
├── package.json              # Root orchestration (concurrently)
├── pnpm-lock.yaml
├── playwright.config.ts      # E2E test config
├── README.md                 # This file
├── PRODUCT.md                # Product requirements
├── DESIGN.md                 # Design system
├── PRIVACY.md                # Privacy policy
├── DEFEND.md                 # Security documentation
├── docs/                     # Images, specs, reports
├── .github/                  # CI/CD workflows
│
├── be/                       # Backend (NestJS)
│   ├── package.json
│   ├── .env.example
│   ├── prisma/
│   │   └── schema.prisma     # 14 database models
│   ├── test/                 # API e2e + DB/SMTP integration tests (real Postgres + Mailpit)
│   │   ├── api.e2e-spec.tslict 
│   │   ├── auth.integration.ts         # register/verify/login/refresh/resend
│   │   ├── submissions.integration.ts  # submit judging (Judge0 stubbed at fetch) + history
│   │   ├── vip.integration.ts          # VIP read policy + VIP lifecycle
│   │   ├── progress.integration.ts     # streak/heatmap, badges, favorites, login analytics
│   │   ├── oauth.integration.ts        # Google OAuth: state/PKCE, account link/match
│   │   ├── db-integration.ts # test-DB guard, truncate, mail helpers
│   │   └── mailpit.ts        # Mailpit API client
│   ├── src/
│   │   ├── main.ts           # Bootstrap (ESM, dotenv, CORS)
│   │   ├── app.module.ts     # Root module
│   │   ├── auth/             # Authentication (JWT, OAuth, tokens)
│   │   ├── judge0/           # Code execution service
│   │   ├── problems/         # Problem management + VIP policy
│   │   ├── submissions/      # Submission history
│   │   ├── progress/         # Streaks, badges, heatmap
│   │   ├── premium/          # Stripe payments + VIP
│   │   ├── admin/            # Admin panel API
│   │   ├── qna/              # Q&A support
│   │   ├── views/            # Page view analytics
│   │   ├── presence/         # Online user tracking
│   │   ├── activity/         # Daily activity tracking
│   │   ├── database/         # Prisma database service
│   │   └── common/           # Throttle guard, cache config
│   ├── tests/performance/    # k6 load tests
│   ├── scripts/              # Seed scripts, E2E guards, CI JWT keygen
│   │   ├── seed-problems.ts / seed-users.ts
│   │   ├── guard-e2e-db.mjs  # refuses to run e2e against Neon production
│   │   └── gen-ci-jwt-keys.mjs # ephemeral RSA keys for the Playwright CI job
│
├── FE/                       # Frontend (Next.js 16)
│   ├── package.json
│   ├── .env.example
│   ├── app/                  # App Router pages
│   │   ├── page.tsx          # Home
│   │   ├── problem/[slug]/   # Problem detail + editor
│   │   ├── premium/          # Premium plans
│   │   ├── sign-in/          # Login
│   │   ├── sign-up/          # Register
│   │   └── ...
│   ├── components/           # React components
│   ├── lib/                  # Utilities
│   └── public/               # Static assets
│
├── admin/                    # Admin Dashboard (Next.js 16)
│   ├── package.json
│   ├── .env.example
│   ├── app/                  # App Router pages
│   │   └── api/[...path]/    # BFF proxy to backend
│   ├── components/           # Admin UI components
│   ├── lib/                  # Utilities
│   └── proxy.ts              # BFF proxy with JWT verification
│
└── e2e/                      # Playwright E2E tests
    ├── smoke.spec.ts
    ├── full-flow.spec.ts
    ├── account-menu.spec.ts
    ├── header-wrap.spec.ts
    └── vip-problems.spec.ts
```

---

## Deployment

The app is deployed on Vercel as 3 separate projects:

- **Frontend:** [https://gocode.appofme.click](https://gocode.appofme.click)
- **Backend API:** [https://api.gocode.appofme.click](https://api.gocode.appofme.click)
- **Admin:** Separate Vercel deployment

Infrastructure:

- **Database:** Neon Postgres (serverless, pooler + direct connection)
- **Judge0:** Self-hosted on Oracle Cloud VM (free tier)

---

## CI/CD

A GitHub Actions workflow is configured (`.github/workflows/ci.yml`). The pipeline runs on push and has four jobs:

- **Frontend checks / Admin checks:** install, lint, typecheck, unit tests, build.
- **Backend checks:** Postgres service + lint + unit tests with coverage gates + migrations + seeds + API e2e + DB/SMTP integration tests + build.
- **Playwright e2e:** Postgres + Mailpit services, ephemeral RSA keys generated per run (`gen-ci-jwt-keys.mjs`, no long-lived secrets), `DISABLE_RATE_LIMIT=1`, real Judge0 via `JUDGE0_URL` / `JUDGE0_API_TOKEN` repo secrets.

---

## Challenges & Solutions

### Challenge: Secure Code Execution

**Problem:** Executing untrusted user code requires strict isolation and resource limits to prevent abuse.

**Solution:** Integrated Judge0 as a self-hosted code execution engine with configurable CPU (2s) and memory (128MB) limits. Submissions are sent via HTTP with authentication tokens.

**Trade-off:** Requires self-hosting and monitoring the Judge0 service.

### Challenge: Refresh Token Security

**Problem:** Stolen refresh tokens could be used indefinitely to generate new access tokens.

**Solution:** Implemented per-device refresh token rotation with a 30-second grace period. Each refresh token can only be used once; a new token is issued on each refresh. Maximum 10 concurrent sessions per user.

**Trade-off:** Increases complexity in token management and requires tracking token state in the database.

### Challenge: Stripe Webhook Reliability

**Problem:** Stripe may deliver the same webhook event multiple times, causing duplicate processing (e.g., granting VIP twice).

**Solution:** Stored Stripe event IDs as primary keys in the `StripeEvent` table. Duplicate events are rejected at the database level.

**Trade-off:** Requires an extra database table and lookup on each webhook.

### Challenge: Privacy-Preserving Analytics

**Problem:** Tracking page views and logins typically requires storing IP addresses, raising privacy concerns.

**Solution:** IP addresses are hashed with a salt (`sha256(salt + ":" + ip)`) before storage. Only the hash is stored, never the raw IP.

**Trade-off:** Cannot reverse-lookup the original IP address if needed for moderation.

---

## What I Learned

- Designing and implementing a modular NestJS backend with authentication, authorization, and rate limiting
- Integrating third-party services (Judge0, Stripe, Google OAuth, Brevo SMTP) into a cohesive system
- Designing a relational database schema with 14 models using Prisma ORM
- Implementing JWT-based authentication with refresh token rotation and OAuth 2.0
- Building a monorepo with pnpm workspaces and deploying to Vercel
- Implementing webhook idempotency and payment processing with Stripe
- Writing 1293 automated tests across five layers (752 BE unit at 87.1% line coverage, 45 DB/SMTP integration, 136 API e2e, 308 FE unit, 52 Playwright)

---

## Future Improvements

- Add Redis for shared caching across multiple instances
- Implement message queues for asynchronous email sending
- Add more comprehensive integration tests
- Implement real-time notifications via WebSocket
- Add more programming languages to the problem library
- Improve observability with structured logging and metrics

