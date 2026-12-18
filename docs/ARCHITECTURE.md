# Sahmura Platform — Software Architecture Document

| | |
|---|---|
| Document | Software Architecture Document (SAD) / System Design Document (SDD) |
| Scope | Every app in the `_sahmura` workspace |
| Status | Describes the system as built, 2026-12-05 |
| Sources | Each app's `CLAUDE.md`, `STATUS.md`, `README.md`, `AGENT.md` and design docs, its `wrangler.toml` files, D1 migrations and Worker source, plus `../CLOUDFLARE.md` |

Each app's own `STATUS.md` and `CLAUDE.md` stay the detailed reference for that app. This document shows
how the apps fit together, the decisions they share, and where the risks are. When an app changes shape
(a new binding, a new domain, a new auth model), update the matching section here too.

---

## 1. Introduction

### 1.1 Purpose

Sahmura is a one-developer business that builds Malay-language learning and family apps for Malaysian
parents, children, students and teachers. This document gives one view of:

- the apps and what each one does,
- the shared services (identity, payment and entitlements, owner admin),
- the Cloudflare runtime and deployment topology,
- data ownership, security and the release process,
- the main architecture decisions and the known risks.

### 1.2 Audience

The owner/developer, future contributors, and coding agents working in any app folder.

### 1.3 Conventions

- **App** means one product folder with its own git repo (`jourdein/<repo>`, private).
- **Hub** means `id-hub` (`id.sahmura.my`), the shared parent identity and payment service.
- Domains are written as `*.sahmura.my`. Every `*.sahmura.win` host 301-redirects to the same host on
  `.my` (see §5.3).

---

## 2. System context

### 2.1 Goals

1. Ship several small products quickly, as a single developer, on one low-cost platform.
2. A parent has **one account** for every paid product: one login, one checkout, one list of what they own.
3. Product apps stay independent. A hub outage must not log out parents already using an app.
4. Data stays minimal: a child's nickname, age, avatar and play data; no parent passwords outside the hub.
5. Every user-facing word is in Bahasa Melayu (Malaysia). Code, comments and docs are in English.
6. No AI calls at runtime. Content (questions, hadith text, audio) is prepared offline and seeded.

### 2.2 Constraints

| Constraint | Effect on the design |
|---|---|
| One developer, no ops team | Serverless only (Cloudflare Workers + D1 + R2). No servers to patch. |
| Small budget | Workers free/paid tier, D1 (SQLite), static assets. No managed Postgres or queues. |
| Malaysian market, MYR payments | ToyyibPay (FPX) as the payment gateway. |
| Children are users | Privacy by default, minimal personal data, parent gates, no ads or pixels inside games. |
| Registered business: SAHMURA DIGITAL HUB (KT0627138-D), sole proprietorship, SSM approved (ezBiz ref EB-A2026121401639, noted 2026-12-18) | Seller is shown with that name, registration number and business address on legal pages and the landing footer. |

### 2.3 Context diagram

```mermaid
flowchart LR
  parent([Parent]) --> landing[sahmura.my<br/>landing]
  parent --> baca[baca<br/>reading game]
  parent --> id[id-hub<br/>login · checkout · entitlements]
  child([Child]) --> baca
  child --> ulangkaji[ulangkaji<br/>maths revision]
  student([Secondary student]) --> qalqalah[qalqalah<br/>tajwid game]
  teacher([Teacher]) --> qalqalah
  family([Family]) --> hadis[hadis<br/>40 Hadith tracker]
  reader([Quran reader]) --> jejak[jejak-quran<br/>offline PWA]
  guru([Class teacher + guardians]) --> kehadiran[kehadiran<br/>Sheets + Apps Script]
  owner([Owner]) --> admin[admin-hub<br/>sales dashboard]

  id <-->|FPX bills, callbacks| toyyib[(ToyyibPay)]
  id -->|Turnstile verify| turnstile[(Cloudflare Turnstile)]
  admin -->|Access JWT| access[(Cloudflare Access)]
  kehadiran -->|reminders| telegram[(Telegram)]
  landing & baca & id -.->|ad pixels on sales/checkout only| ads[(Meta Pixel · GTM)]
```

---

## 3. App catalogue

| App (folder) | Host | Users | Kind | Version | Backend | Auth | Status |
|---|---|---|---|---|---|---|---|
| **id-hub** | `id.sahmura.my` | Parents | Shared service | 0.6.1 | Worker + D1 `id-hub` | Email + password (PBKDF2), Turnstile | Live, real payments |
| **admin-hub** | `admin.sahmura.my` | Owner | Internal tool | 0.2.2 | Worker + read-only D1 ×2 | Cloudflare Access + JWT check | Live, read-only |
| **baca** (`baca.sahmura.win/`) | `baca.sahmura.my` | Children 4–7, parents | Paid product | 2.2.0 | Worker + D1 `misi-baca-lancar` + R2 audio | SSO from id-hub | Live, pre-launch (no ads yet) |
| **qalqalah** (`qalqalah.sahmura.win/`) | `qalqalah.sahmura.my` | Secondary students, teacher | Free product | 1.0.1 | Worker + D1 `qalqalah` + cron | Teacher password; class code + optional PIN | Live |
| **ulangkaji** | `ulangkaji.sahmura.my` | One family's kids, parent | Family app | 0.2.0 | Single Worker (Hono) + D1 `ulangkaji` | Parent password, paired devices, kid PIN | Live (family use) |
| **hadis** | `hadis.sahmura.my` | Families | Family app | 1.0.0 | Single Worker (Hono) + D1 `hadis` | Join link → device cookie, no login | Live |
| **jejak-quran** (`quran-recitation-tracker/`) | `jejak-quran.sahmura.my` | Quran readers | Free product | 1.1.7 | None (IndexedDB on device) | None | Live (Cloudflare Pages) |
| **kehadiran** | Google (per teacher) | Class teacher, guardians | Template | — | Google Sheets + Apps Script | Teacher code in URL | v1 in development |
| **landing** (`sahmura.win/`) | `sahmura.my`, `www` | Public | Static site | — | Static assets Worker | None | Live |
| **audio-tts** | — | Owner (offline) | Build tool | — | Python CLI → NanoGPT TTS | API key in env | Used for baca audio |

---

## 4. Architecture overview

### 4.1 Building blocks

```mermaid
flowchart TB
  subgraph edge[Cloudflare edge · zones sahmura.my + sahmura.win]
    redirect[.win → .my 301 redirect rules]
    accessgate[Cloudflare Access<br/>admin.sahmura.my]
  end

  subgraph shared[Shared services]
    idfe[id-hub-frontend<br/>static SPA]
    idapi[id-hub-api Worker<br/>/api/*]
    iddb[(D1 id-hub)]
    adminfe[admin-hub-frontend]
    adminapi[admin-hub-api Worker]
  end

  subgraph products[Product apps]
    bacafe[baca frontend<br/>sales page + /app SPA]
    bacaapi[baca API Worker]
    bacadb[(D1 misi-baca-lancar)]
    r2[(R2 misi-baca-lancar-audio)]
    qqfe[qalqalah frontend]
    qqapi[qalqalah API Worker<br/>+ daily cron]
    qqdb[(D1 qalqalah)]
    uk[ulangkaji Worker<br/>assets + Hono API]
    ukdb[(D1 ulangkaji)]
    hd[hadis Worker<br/>assets + Hono API]
    hddb[(D1 hadis)]
    jq[jejak-quran<br/>Pages, static PWA]
    land[sahmura-landing<br/>static]
  end

  idapi --> iddb
  adminapi -. SELECT only .-> iddb
  adminapi -. SELECT only .-> bacadb
  bacaapi --> bacadb
  bacaapi --> r2
  qqapi --> qqdb
  uk --> ukdb
  hd --> hddb
  idapi == signed SSO token via browser redirect ==> bacaapi
```

### 4.2 Architectural style

- **Independent apps on a shared platform.** Each app is its own repo, its own Worker(s), its own D1
  database and its own release cycle. Apps share no code packages; shared patterns are copied and kept
  aligned by convention (`../CLAUDE.md`, `../CLOUDFLARE.md`).
- **Same-origin frontend + API.** Each app has one hostname. The SPA and `/api/*` share it, so there is no
  CORS and cookies stay first-party.
- **Central identity, local sessions.** id-hub owns parent identity, payments and entitlements. Product apps
  accept a short-lived signed token once, then run their own session (§6.1).
- **Edge-only, stateless compute.** Workers keep no state between requests; all state is in D1, R2 or the
  browser (localStorage / IndexedDB).

---

## 5. Deployment view

### 5.1 Platform

| Resource | Used for |
|---|---|
| Cloudflare Workers | All APIs and all static frontends (Workers Static Assets) |
| Cloudflare Pages | jejak-quran only (`jejak-quran` project) |
| D1 (SQLite) | One database per app with a backend: `id-hub`, `misi-baca-lancar`, `qalqalah`, `ulangkaji`, `hadis` |
| R2 | `misi-baca-lancar-audio` (baca's recorded voice lines) |
| Cron Triggers | qalqalah daily cleanup, 19:00 UTC (03:00 MYT) |
| Turnstile | Bot check on id-hub register/login |
| Zero Trust Access | Gate in front of `admin.sahmura.my` |
| Email Routing | `support@` inbound forwarding (no sending service yet) |
| Google Apps Script | kehadiran (outside Cloudflare) |

### 5.2 Worker layout patterns

Three patterns are in use.

**A. Two Workers per app** (id-hub, baca, qalqalah, admin-hub). A static-assets Worker owns the custom
domain; an API Worker owns a more specific route `<host>/api/*`, which wins for that path.

```mermaid
flowchart LR
  req[https://baca.sahmura.my/...] --> r{path}
  r -->|/api/*| api[misi-baca-lancar-api<br/>workers/wrangler.toml<br/>route pattern]
  r -->|anything else| fe[misi-baca-lancar-kids<br/>root wrangler.toml<br/>custom domain + dist/]
```

**B. One Worker per app** (ulangkaji, hadis). One Worker with `[assets]` and `run_worker_first = ["/api/*"]`.
`/api/*` reaches a Hono app; everything else is a static asset, with SPA fallback to `index.html`. Built with
`@cloudflare/vite-plugin`, so `bun run dev` runs Vite, the Worker and local D1 together. This is the pattern
for new apps.

**C. Static only** (landing on Workers Static Assets, jejak-quran on Pages).

### 5.3 Domains and routing

- `sahmura.my` is the primary zone since 2026-12-03. Every Worker lists its `.my` host first.
- Each Worker also keeps its `.win` host, only so the DNS record exists. Redirect rules on the
  `sahmura.win` zone run before Workers and send `http(s)://*sahmura.win/*` → `https://${1}sahmura.my/${2}`
  (301, query kept). Always Use HTTPS is on for `sahmura.my`.
- `admin.sahmura.my` and `admin.sahmura.win` are two hostnames on **one** Access application, so one AUD tag
  stays valid.
- Folder names (`baca.sahmura.win/`, `qalqalah.sahmura.win/`, `sahmura.win/`) predate the move and were
  kept.

### 5.4 Release pipeline

Every app with a backend follows the same release process (`../CLAUDE.md`):

```mermaid
flowchart LR
  bump[Bump version in package.json<br/>+ CHANGELOG section] --> tag[Commit, tag vX.Y.Z]
  tag --> rel[Publish GitHub Release]
  rel --> verify[verify job<br/>install · typecheck · validate content<br/>unit + worker tests · build · e2e]
  verify --> deploy[deploy job · production environment<br/>D1 migrations apply --remote<br/>wrangler deploy]
```

- Draft releases don't deploy; pre-releases run verify only.
- The deploy job uses the `CLOUDFLARE_API_TOKEN` / `CLOUDFLARE_ACCOUNT_ID` repo secrets and refuses to run
  while `wrangler.toml` has a placeholder D1 `database_id`.
- `ci.yml` runs typecheck/tests/build on every push or PR (admin-hub, id-hub, ulangkaji, hadis).
- The version is injected at build time as `__APP_VERSION__` (`vite.config.ts` `define`) and shown in-app.
- jejak-quran has its own Pages workflow, which checks that the tag matches `src/version.js`.
- Deploys go through releases, not by hand. Exceptions: the landing page, and seeding ulangkaji content
  (`db:seed:remote`), both manual.
- Worker secrets are set by hand with `wrangler secret put`; they are never in a repo.

### 5.5 Repositories

| Folder | GitHub (private) | Workflows |
|---|---|---|
| `admin-hub` | `jourdein/admin-hub` | ci, release-deploy |
| `baca.sahmura.win` | `jourdein/baca.samura.win` | release-deploy |
| `hadis` | `jourdein/hadis` | ci, release-deploy |
| `id-hub` | `jourdein/id-hub` | ci, release-deploy |
| `qalqalah.sahmura.win` | `jourdein/qalqalah.sahmura.win` | release-deploy |
| `quran-recitation-tracker` | `jourdein/quran-recitation-tracker` | deploy-cloudflare-pages |
| `ulangkaji` | `jourdein/ulangkaji` | ci, release-deploy |
| `kehadiran` | none yet | — |
| workspace root | this repo: `CLAUDE.md`, `CLOUDFLARE.md`, `sahmura.win/`, `.claude/launch.json`, `docs/` | — |

---

## 6. Shared services

### 6.1 id-hub — identity, checkout, entitlements

**Responsibility.** Parent registration and login, checkout for every paid product, and the single
entitlements table. Parent-facing only.

**Stack.** React 19 + TypeScript + Vite SPA; API Worker (plain `fetch` router) in `workers/src/`.

| Module | Role |
|---|---|
| `workers/src/index.ts` | Routing, auth, checkout, `finalizeOrder`, SSO issuing |
| `workers/src/crypto.ts` | PBKDF2, token hashing, SSO token HMAC sign/verify |
| `workers/src/payments.ts` | Provider interface: `createPayment` / `checkPayment` (`mock` or `toyyibpay`) |
| `workers/src/toyyibpay.ts` | ToyyibPay client: `createBill`, `getBillTransactions`, callback hash |
| `workers/src/validation.ts` | Input validation |
| `src/App.tsx`, `src/Turnstile.tsx`, `src/metaPixel.ts` | Login/register, dashboard, checkout pages, Turnstile widget, Purchase event |

**API.** `/api/health`, `/api/auth/{register,login,logout}`, `/api/me`, `/api/apps`, `/api/products`,
`/api/entitlements`, `/api/checkout`, `/api/payments/{status,callback}`, `/api/payments/mock/complete`
(404 unless provider is `mock`), `/api/sso/token`.

**Data (D1 `id-hub`).** `parents`, `auth_sessions`, `registered_apps` (slug, `access` free|paid,
`return_url_prefix`, `public_url`), `products`, `entitlements`, `orders` (provider, return URL, status),
`mock_payments`, `rate_limits`.

#### SSO handshake (redirect-based)

Decision: a redirect with a signed token, not a shared `Domain=.sahmura.my` cookie, so each app keeps its
own session format and trust boundary.

```mermaid
sequenceDiagram
  autonumber
  participant P as Parent's browser
  participant A as baca (frontend)
  participant H as id-hub
  participant AW as baca API Worker
  P->>A: Click "Log Masuk" / "Akaun & Data"
  A->>P: Redirect to id.sahmura.my/?app=baca&return=<url>
  P->>H: Log in (Turnstile + password)
  H->>H: POST /api/sso/token {app, returnUrl}<br/>check returnUrl against return_url_prefix
  H->>P: Redirect to <return>?token=base64url(claims).hmacHex
  P->>A: Load /app/?token=...
  A->>AW: POST /api/auth/sso {token} (token stripped from URL first)
  AW->>AW: Verify HMAC (SSO_SECRET), exp, app=='baca', single use (sso_used_tokens)
  AW->>AW: Upsert parent by hub pid; mirror baca-full entitlement
  AW->>P: baca's own session (30 days)
```

- Claims: `{ pid, email, app, ents: [{ product, plan, exp }], iat, exp }`; 2-minute expiry; plain
  `base64url(JSON).hmacHex`, not JWT.
- No purchase is needed to sign in; `ents` may be empty and the app decides what to unlock.
- The app verifies locally with the shared `SSO_SECRET`, with no call back to the hub. If the hub is down,
  existing app sessions keep working; only new sign-ins stop.
- The token goes before any `#` fragment in the return URL.

#### Checkout and payment

```mermaid
sequenceDiagram
  autonumber
  participant P as Parent's browser
  participant S as baca sales page
  participant H as id-hub API
  participant T as ToyyibPay
  S->>P: Buy button (Meta InitiateCheckout, GTM begin_checkout)
  P->>H: /?app=baca&return=<url>&buy=baca-full → checkout page
  P->>H: Register/login + POST /api/checkout
  H->>H: Create order (pending)
  H->>T: createBill
  H->>P: Redirect to ToyyibPay bill page (FPX)
  P->>T: Pay
  T-->>H: Server-to-server callback (a nudge only)
  T->>P: Redirect to /checkout/return
  P->>H: GET /api/payments/status
  H->>T: getBillTransactions (source of truth)
  H->>H: finalizeOrder → paid (grant entitlement) or failed
  H->>P: "Teruskan ke baca" → SSO handshake above
```

- `finalizeOrder` never trusts a callback body; it always re-checks with `getBillTransactions`.
- `PAYMENT_PROVIDER = "toyyibpay"`, `TOYYIBPAY_ENV = "production"` since v0.5.0 (2026-12-04). `mock` is for
  local runs only: it lets anyone "pay" for free.
- Meta `Purchase` fires once on `/checkout/return` when the order is paid (skipped for mock orders in
  production builds).

### 6.2 admin-hub — owner dashboard

**Responsibility.** Cross-product sales and usage visibility for the owner. Read-only today; manual
grant/revoke/refund are not built.

- **Stack.** React 19 + Vite + Tailwind v4 + shadcn/ui; API Worker with `/api/{me,overview,apps,parents,orders}`.
- **Data.** Binds two D1 databases by ID and only runs `SELECT`: `ID_DB` (id-hub: parents, apps, products,
  entitlements, orders) and `BACA_DB` (baca: children and play data). It owns no schema. Mock orders are
  labelled as tests and not counted as revenue. Usage for another app = bind its D1 + add an `APP_USAGE`
  entry.
- **Auth.** Cloudflare Access at the edge, gated to an email allowlist. The Worker does not rely on that
  alone: `workers/src/access.ts` verifies the `Cf-Access-Jwt-Assertion` RS256 token (signature against the
  team certs, `ACCESS_AUD`, issuer, expiry, email in `ADMIN_ALLOWED_EMAILS`) and fails closed. Fully separate
  from parent SSO: no shared session, cookie or login UI.

---

## 7. Product apps

### 7.1 baca — MISI BACA LANCAR KIDS

A Bahasa Melayu reading-adventure game for ages 4–7: 6 worlds × 4 age levels, 415 authored activities,
13 activity engines, adaptive learning. The detailed engineering reference is
`baca.sahmura.win/docs/ARCHITECTURE.md`.

```
Browser (React 19 + TS, Vite)                       Cloudflare
  Sales page (static, domain root)                    misi-baca-lancar-kids: dist/ (sales) + dist/app/ (game)
  Game at /app:                                       misi-baca-lancar-api: /api/*
    Screens → SessionPlayer (game engine)               auth/sso · me · sync · export · account delete
    → ActivityRenderer → 13 activity engines            content/:world (entitlement-gated) · audio/<key>.mp3
    → Gesture engine (Stage + pointer DnD)            D1 misi-baca-lancar
    → AudioEngine (R2 recording → ms-MY TTS)          R2 misi-baca-lancar-audio
    → AdaptiveLearningEngine · RewardSystem           SSO from id.sahmura.my
    → Store → localStorage (guest) / Sync (signed in)
```

- **Activity lifecycle.** `READY → PLAYING → VALIDATING → CORRECT | RETRY → CELEBRATING → COMPLETED`, held in
  a ref in `SessionPlayer`. Engines emit structured interaction data; `answerValidator.ts` (pure) decides
  correctness. Visual position is never the answer.
- **Access modes.** `VITE_ACCESS_MODE=open` bundles all content. Production uses `server`: each world bank
  comes from `GET /api/content/:world`, served only to signed-in parents with `baca-full`
  (`CONTENT_ACCESS = "entitled"`). The demo bank is always bundled and free.
- **Sync.** Guest play lives in localStorage. Signed-in parents get automatic sync (on open, ~5 s after
  progress changes, on page hide / back online) to `/api/sync`, which whitelists fields.
- **Data (D1).** `parents` and `entitlements` (mirrors of the hub, keyed by hub `pid`), `auth_sessions`,
  `sso_used_tokens`, `children`, `child_settings`, `worlds`, `skills`, `activities` (generated seed),
  `play_sessions`, `answers`, `skill_mastery`, `world_progress`, `stickers`, `child_stickers`,
  `child_rewards`, `rate_limits`.
- **Audio.** 991 recordings in R2 (made offline with `audio-tts`), served at `/api/audio/<key>.mp3`. Not yet
  switched on: `VITE_AUDIO_BASE` is unset in production, so the device's `ms-MY` speech voice is used.
- **PWA.** Installable under `/app/`; the service worker does no caching (no offline mode).

### 7.2 qalqalah — tajwid game

A qalqalah (tajwid) learning game for secondary students, classified per the KSSM textbook. Quran text comes
from Tanzil (Uthmani), never typed by hand; Amiri Quran font is self-hosted.

- **Stack.** React 19 + Vite SPA; API Worker (`workers/src/index.ts`, `admin.ts`, `code.ts`).
- **API.** `/api/classes` (list, join with optional PIN, submit level results, leaderboard),
  `/api/admin/{login,logout,session,classes}`.
- **Auth.** One teacher (the owner) signs in at `/guru` with a single `ADMIN_PASSWORD` secret, 12-hour session
  cookie, rate limited (10 per 15 min per network, 100 per hour overall). Students join a class by code, with
  an optional access PIN. No student accounts.
- **Data (D1).** `classes` (code, listed/open, PIN, `show_board`), `attempts`, `rate_limits`.
- **Retention.** A daily cron (03:00 MYT) deletes classes inactive for 365 days with their attempts, and old
  rate-limit rows.

### 7.3 ulangkaji — maths revision

A Matematik revision app (latih tubi drills and timed papers) for one family's children (Tahun 4 and
Tingkatan 2). Installed as a home-screen web app.

- **Stack.** Pattern B single Worker: Hono API with `basePath('/api')`, Drizzle ORM, Zod schemas;
  React 19 + TanStack Query + Tailwind/shadcn + KaTeX. `shared/` holds answer checking, progress maths and
  Zod schemas used by the Worker, the UI and the content scripts.
- **Auth, in three layers.** Parent password (`ADMIN_PASSWORD`) → parent session; the same password pairs a
  device (`/api/devices/pair`) → device session; a child picks their name and enters a PIN → kid session.
  Sessions are HMAC-signed cookies (`SESSION_SECRET`) with lifetimes of 12 hours (parent), 400 days
  (device) and 30 days (kid). Password attempts are rate limited per IP.
- **Data (D1).** `topics`, `papers`, `parts`, `questions`, `exams`, `attempts`, `kids`, `devices`,
  `badges`, `certificates`, `reports`, `rate_limits`.
- **Rules.** No AI at runtime; questions are prepared offline into `content/**/*.json`, validated, built into
  `database/seed/content.sql` and seeded by hand. Accepted answers never reach the client before it submits.
  Re-seeding never overwrites a part the parent edited (`parent_edited = 1`). Certificates have a public
  verify URL (`/api/certificates/:code`).

### 7.4 hadis — Hadis Keluarga

A family 40 Hadith (an-Nawawi) reading tracker: the family reads aloud in turns, 5 a day, with
day/week/month stats. The goal is togetherness, so there is no streak shaming.

- **Stack.** Same as ulangkaji (Pattern B, Hono + Drizzle + Zod, React + TanStack Query). Content is built
  offline into `content/hadis.json`.
- **Auth.** No login. Creating a family needs the `SETUP_KEY` secret once. The parent shares a join link /
  QR (`/sertai/<token>`); each device that joins gets a long-lived httpOnly cookie whose SHA-256 hash is
  stored in `devices`. A revoked device gets 401. The device is recorded but not trusted as a person.
- **Data (D1).** `families`, `members`, `devices`, `readings`. A reading is an event; undo sets `undone_at`
  instead of deleting. `local_date` is computed on the server in Asia/Kuala_Lumpur; weeks start Monday.
  `family_id` is on every table so accounts (or id-hub) can be added later with one link table.
- **Sync.** The client polls `GET /api/state` every ~3 s while visible. Writes return the new state.
  "Next" is applied only if the client's `current_hadith` is still current (optimistic concurrency).

### 7.5 jejak-quran — Quran recitation tracker

A mobile-first, offline-first PWA for tracking Quran reading by juz and by five daily prayer-time windows.

- Plain JavaScript (`src/app.js`, `data.js`, `storage.js`), no build step, no runtime libraries.
- All data in IndexedDB on the device, with JSON export/import. No account, analytics or backend.
- The service worker caches the app shell and Tanzil text/metadata for offline use.
- Registered in id-hub as a free app (`access = 'free'`), but it doesn't use SSO.
- Hosted on Cloudflare Pages, custom domain via CNAME.

### 7.6 kehadiran — class attendance

A Google Sheet + Apps Script template for one class teacher. Guardians report a pupil's absence through a
fixed form link; the teacher gets one daily list to enter into IDMe; a daily trigger sends a Telegram
reminder.

- `Domain.js` holds pure rules (tested under Node); `Store.js` maps Sheets to objects, with secrets in Script
  Properties; `Api.js` handles `doGet` and `google.script.run`; `Peringatan.js` handles the trigger and
  Telegram; HTML files are the form, teacher page and setup sidebar.
- Outside the Cloudflare platform and the release pipeline. Decisions in `kehadiran/docs/adr/`.

### 7.7 Landing page and audio-tts

- **Landing** (`sahmura.win/public/`): static HTML on Worker `sahmura-landing` (`sahmura.my`, `www`). Lists
  public apps and the support contact. Deployed by hand.
- **audio-tts**: Python CLI that turns a text file or a `key,text` CSV into one audio file per line through the
  NanoGPT TTS API; `map_to_keys.py` maps numbered output back to keys. Used offline to fill baca's R2
  bucket. Never called at runtime.

---

## 8. Data view

### 8.1 Ownership

```mermaid
flowchart LR
  subgraph idhub[D1 id-hub · source of truth]
    parents --- entitlements
    parents --- orders
    registered_apps --- products
  end
  subgraph baca[D1 misi-baca-lancar]
    bparents[parents mirror] --- children --- play[play data]
    bents[entitlements mirror]
  end
  idhub -- "SSO token (pid, ents)<br/>at each sign-in" --> bparents
  idhub -- "SSO token" --> bents
  admin[admin-hub] -. read .-> idhub
  admin -. read .-> baca
```

| Data | Owner | Copies |
|---|---|---|
| Parent identity, password hash | id-hub | baca keeps `parents(id = hub pid, email)`, no password |
| Orders, payments | id-hub | — |
| Entitlements | id-hub | baca mirrors `baca-full`, refreshed at each SSO sign-in |
| Children, progress, scores | each product app | — |
| Classes and attempts | qalqalah | — |
| Family readings | hadis | — |
| Kids, attempts, reports | ulangkaji | — |
| Quran reading history | the user's device (jejak-quran) | user's own JSON export |

### 8.2 Data rules

- Migrations live in each app's `database/migrations/` and are applied by the release workflow. baca's
  content seed (`0002_seed_content.sql`) is generated from the content bank; ulangkaji's seed is a manual step.
- An app that adds a column must migrate before deploying the Worker that reads it (qalqalah's upgrade notes
  spell out this order).
- Session tokens and device tokens are stored only as SHA-256 hashes.
- baca offers data export and full cascade deletion in the parent area.

---

## 9. Security view

| Area | Control |
|---|---|
| Parent passwords | Only in id-hub, PBKDF2-SHA256, 100k iterations |
| Bots on login/register | Turnstile with a per-endpoint action check; D1-backed rate limits |
| Cross-app sign-in | HMAC-SHA256 token, 2-minute expiry, single use, `app` must match, return URL checked against a registered prefix |
| Sessions | id-hub and baca: opaque random tokens, stored hashed. qalqalah and ulangkaji: stateless HMAC-signed cookies (HttpOnly, Secure, SameSite=Strict in ulangkaji). All first-party on each app's own host |
| Payment integrity | Gateway lookup (`getBillTransactions`) decides paid/failed; callbacks only trigger the lookup |
| Content paywall | baca world banks are served by the Worker only with an active entitlement; `Vary: Authorization` |
| Owner admin | Cloudflare Access + JWT verified in the Worker, fail closed; D1 bindings used read-only |
| Shared-password apps | qalqalah and ulangkaji: secret password, constant-time compare, per-IP rate limits |
| Device-trust apps | hadis: setup key to create, revocable hashed device cookies |
| Secrets | `wrangler secret put` per Worker; never in a repo; frontend holds no secrets |
| Children's privacy | Nickname, age, avatar and play data only; ad pixels on sales pages and checkout success only, never in games |
| Origins | Same-origin frontend + API; `ALLOWED_ORIGIN` lists prod and localhost dev ports |

**Secret inventory** (names only):

| Worker | Secrets |
|---|---|
| id-hub-api | `SSO_SECRET`, `TURNSTILE_SECRET`, `TOYYIBPAY_SECRET_KEY`, `TOYYIBPAY_CATEGORY_CODE` |
| misi-baca-lancar-api | `SSO_SECRET` (same value as id-hub) |
| qalqalah-api | `ADMIN_PASSWORD` |
| ulangkaji | `ADMIN_PASSWORD`, `SESSION_SECRET` |
| hadis | `SETUP_KEY` |
| GitHub repos | `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`; repo variable `TURNSTILE_SITE_KEY` (id-hub) |

---

## 10. Cross-cutting concerns

| Concern | Approach |
|---|---|
| Language | All UI and learner content in Bahasa Melayu (Malaysia); ulangkaji routes it through `t()` in `src/i18n/` |
| Toolchain | Bun; TypeScript; Vite 8; React 19. Node ≥ 22.12 for local wrangler (see `../CLOUDFLARE.md` gotchas) |
| Testing | Vitest unit tests; Worker tests (baca: bun:sqlite as D1; ulangkaji/hadis: workerd + local D1 via `@cloudflare/vitest-plugin`); Playwright E2E with mocked API; content validators |
| Content | Authored offline, validated by script, seeded into D1 or bundled. No runtime AI |
| Versioning | Semver in `package.json`, `CHANGELOG.md`, tag + GitHub Release, version shown in-app |
| Local dev | `.claude/launch.json` holds dev-server configs for each app (ports 5173–5188, 8787–8788) |
| Email | Inbound only (Cloudflare Email Routing → owner's inbox). Replies sent by hand. No transactional email |
| Analytics | GTM + Meta Pixel on baca's sales pages; Meta `Purchase` on id-hub checkout success. Nothing in games |
| Observability | Worker logs in the Cloudflare dashboard; `/api/health` on each API. No alerting |

---

## 11. Architecture decisions

| # | Decision | Why | Where recorded |
|---|---|---|---|
| D1 | Cloudflare Workers + D1 for every backend | Serverless, cheap, one platform for a solo developer | `../CLOUDFLARE.md` |
| D2 | One subdomain per app, API under `/api/*` on the same host | No CORS, first-party cookies | `../CLOUDFLARE.md` |
| D3 | Central id-hub for parent identity, payments and entitlements | One account across products; no duplicated auth | `id-hub/AGENT.md` §2 |
| D4 | Redirect SSO with an HMAC token, not a shared parent-domain cookie | Loose coupling; apps survive a hub outage | `id-hub/AGENT.md` §3 |
| D5 | baca replaced its own auth with the hub (no coexistence) | Never public, so no real accounts to migrate | `id-hub/AGENT.md` §6 |
| D6 | Separate owner admin on its own host, behind Cloudflare Access | Keeps owner data out of the parent-facing blast radius | `admin-hub/AGENT.md` §1, §3 |
| D7 | ToyyibPay, and the gateway lookup (not the callback) decides payment state | MYR/FPX support; callback bodies aren't fully documented | `id-hub/CLAUDE.md` |
| D8 | Single-Worker pattern (assets + `run_worker_first`) for new apps | One config, one deploy, integrated dev server | `../CLOUDFLARE.md` |
| D9 | Each app is its own repo with release-triggered deploys | Independent release cycles; tested before deploy | `../CLAUDE.md` |
| D10 | `sahmura.my` primary, `.win` redirects at the edge | Local brand domain; no broken old links | `../CLOUDFLARE.md` |
| D11 | No AI at runtime | Cost, predictability and content review | `ulangkaji/CLAUDE.md`, `hadis/CLAUDE.md` |
| D12 | Family apps (ulangkaji, hadis) use app-local auth, not id-hub | Not sold yet; keep simple; `family_id` keeps an id-hub link possible | each app's design doc |

---

## 12. Risks and technical debt

| # | Risk / debt | Impact | Suggested action |
|---|---|---|---|
| R1 | ToyyibPay server-to-server callback not yet seen in production | A parent who closes the tab before the return page stays `pending` | Watch the first real purchase in Worker logs; refund it after |
| R2 | Entitlement changes reach baca only at the next SSO sign-in | A refund doesn't remove access until the 30-day session ends or the parent signs in again | Add periodic re-check or a hub → app revoke signal before subscriptions or volume refunds |
| R3 | `SSO_SECRET` distributed by hand, one shared key for all apps | Rotation needs coordinated redeploys; one leak affects all apps | Per-app keys (key id in token) when a second paid app arrives |
| R4 | No transactional email | No receipts or password reset by email | Add Brevo/Resend with DKIM on `sahmura.my` before launch traffic grows |
| R5 | No monitoring or alerting | Failures are found by users | Cloudflare notifications on Worker errors; uptime check on `/api/health` |
| R6 | id-hub has no automated tests | Regressions in the payment path | Commit the 19-step curl script as Worker tests |
| R7 | Abandoned checkouts stay `pending` forever | Clutter in orders | Cron cleanup, as qalqalah does |
| R8 | Read-only admin; manual grants/refunds mean direct D1 edits | Error-prone support work | Add audited admin write actions |
| R9 | WebKit/Safari not tested locally; baca not checked on a real iPhone | Most Malaysian parents use phones | Rely on CI WebKit runs; do one manual iPhone pass before ads |
| R10 | Shared patterns are copied, not packaged (crypto, rate limiting, sessions) | Fixes must be repeated in each app | Accept for now; extract a small shared package if a fourth copy appears |
| R11 | Local Node 22.7 too old for local wrangler | Friction; workarounds with the global binary | Upgrade Node to ≥ 22.12 everywhere |
| R12 | baca recorded audio uploaded but off | Children hear device TTS, quality varies by device | Decide and release `VITE_AUDIO_BASE` |
| R13 | Content not yet reviewed by an educator (baca KSSR mapping, 415 activities) | Product/reputation risk | Educator review before scaling ads |

---

## 13. Glossary

| Term | Meaning |
|---|---|
| Entitlement | A record that a parent owns a product (e.g. `baca-full`), with plan and expiry |
| `pid` | The hub's parent id, used as the parent key in product apps |
| Registered app | A row in id-hub `registered_apps`: slug, free/paid, allowed return URL prefix |
| SSO token | Short-lived `base64url(claims).hmacHex` token that hands a hub sign-in to an app |
| Pattern A / B / C | Two-Worker app / single Worker with assets / static only (§5.2) |
| Latih tubi | Drill practice (ulangkaji) |
| Guru / Penjaga / Murid | Teacher / guardian / pupil |
| KSSR / KSSM | Malaysian primary / secondary school curriculum standards |
| FPX | Malaysian online banking payment network, used through ToyyibPay |
