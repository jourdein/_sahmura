# Sahmura platform — architecture

How the apps fit together, as built (updated 2026-12-18). Live versions and open work: `docs/STATUS.md`.
Per-app detail: each app's `CLAUDE.md`. Account and deploy conventions: `../CLOUDFLARE.md`.
Update the matching section when an app changes shape (new binding, domain or auth model).

## Business and principles

- One developer, trading as SAHMURA DIGITAL HUB (KT0627138-D, SSM approved; ezBiz ref EB-A2026121401639). Seller name,
  number and address appear on legal pages and the landing footer.
- Malay-language learning and family apps for Malaysian parents, children, students, teachers. All UI and learner
  content in Bahasa Melayu (Malaysia); code, comments, docs in English.
- One parent account across paid products (id-hub). Product apps stay independent: a hub outage doesn't sign anyone out.
- Minimal data: a child's nickname, age, avatar, play data. No parent passwords anywhere.
- No AI at runtime: content (questions, hadith, audio) prepared offline, validated, seeded.
- Serverless only on Cloudflare (Workers, D1, R2). Payments: ToyyibPay (FPX, MYR).

## Apps

| App (folder) | Host (`*.sahmura.my`) | Users | Backend | Auth |
|---|---|---|---|---|
| id-hub | `id` | Parents | 2 Workers + D1 `id-hub` | Email + 6-digit code, Turnstile |
| admin-hub | `admin` | Owner | 2 Workers, read-only D1 ×2 | Cloudflare Access + JWT check in Worker |
| baca (`baca.sahmura.win/`) | `baca` | Children 4–7, parents | 2 Workers + D1 `misi-baca-lancar` + R2 audio | SSO from id-hub |
| qalqalah (`qalqalah.sahmura.win/`) | `qalqalah` | Secondary students, teacher | 2 Workers + D1 `qalqalah` + daily cron | Teacher password; class code + optional PIN |
| ulangkaji | `ulangkaji` | One family's kids, parent | 1 Worker (Hono) + D1 `ulangkaji` | Parent password, paired devices, kid PIN |
| hadis | `hadis` | Families | 1 Worker (Hono) + D1 `hadis` | Join link → hashed device cookie, no login |
| jejak-quran (`quran-recitation-tracker/`) | `jejak-quran` | Quran readers | None (IndexedDB), Cloudflare Pages | None |
| landing (`sahmura.win/`) | apex + `www` | Public | Static assets Worker, deployed by hand | None |
| kehadiran | Google (per teacher) | Class teacher, guardians | Sheets + Apps Script, Telegram reminders | Teacher code in URL |
| audio-tts | — | Owner, offline | Python CLI → NanoGPT TTS | API key in env |

Paid: baca (`baca-full`, RM27 one-time). Free: qalqalah, jejak-quran (registered in id-hub as `access = 'free'`, no SSO).
Family apps (ulangkaji, hadis) use app-local auth; `family_id` on every hadis table keeps an id-hub link possible.

## Platform

- **Domains:** `sahmura.my` primary; every `*.sahmura.win` URL 301-redirects to the same path on `.my` (edge rules).
- **Worker patterns:** A = two Workers per host (static-assets frontend on the custom domain + API Worker on route
  `<host>/api/*`): id-hub, baca, qalqalah, admin-hub. B = one Worker with `[assets]` + `run_worker_first = ["/api/*"]`,
  Hono API, `@cloudflare/vite-plugin` (default for new apps): ulangkaji, hadis. C = static only: landing, jejak-quran.
- Frontend and API share one host: no CORS, first-party cookies.
- **Other services:** Turnstile (id-hub code requests), Zero Trust Access (admin), Email Routing (`support@sahmura.my`
  inbound), Resend (id-hub outbound from `no-reply@mail.sahmura.my`), cron (qalqalah cleanup 03:00 MYT).
- **Release:** bump `package.json` + CHANGELOG, tag, publish GitHub Release → verify job (typecheck, content
  validation, unit + worker tests, build, e2e) → deploy job (D1 migrations, `wrangler deploy`). Drafts don't deploy.
  jejak-quran has its own Pages workflow (tag must match `src/version.js`). Manual: landing, ulangkaji content seed.
- **Repos** (private, `jourdein/…`): admin-hub, baca.samura.win (sic), hadis, id-hub, qalqalah.sahmura.win,
  quran-recitation-tracker, ulangkaji. kehadiran and the workspace root (CLAUDE.md, CLOUDFLARE.md, docs/,
  sahmura.win/, audio-tts/) are local git only.

## id-hub (shared identity, checkout, entitlements)

- **Sign-in:** email → 6-digit code (Resend; single use, 10 min, 5 tries, same reply for known/unknown emails).
  Opaque session tokens stored as SHA-256 hashes. D1 rate limits.
- **Checkout:** from an app's `?app=<slug>&return=<url>&buy=<product>` link. Guest: email only → "Semak e-mel anda"
  confirm screen (typo hint) → ToyyibPay bill. Known email: code first. Return to `/checkout/return`, then
  "Teruskan ke <app>" via SSO. Payment-confirmed email once per order.
- **Payment truth:** `finalizeOrder` always asks ToyyibPay (`getBillTransactions`); the callback and return page only
  trigger that check. `mock` provider is local-only (gives free access). ToyyibPay shows two rows per paid bill; one charge.
- **API:** `/api/health`, `/api/auth/{code,verify,logout}`, `/api/me`, `/api/apps`, `/api/products`,
  `/api/entitlements`, `/api/checkout`, `/api/checkout/guest`, `/api/payments/{status,callback}`,
  `/api/payments/mock/complete`, `/api/sso/token`, `/api/apps/entitlements`.
- **D1:** `parents`, `auth_sessions`, `login_codes`, `registered_apps` (slug, free|paid, `return_url_prefix`),
  `products`, `entitlements`, `orders`, `mock_payments`, `rate_limits`.
- **Analytics:** Meta `Purchase` (browser Pixel) on `/checkout/return` for paid orders. Conversions API planned.

### SSO to product apps

1. App sends the parent to `id.sahmura.my/?app=<slug>&return=<url>`; parent signs in.
2. Hub checks `return` against `return_url_prefix`, redirects to `<return>?token=…` (token placed before any `#`).
   Token = `base64url(claims).hmacHex` with `SSO_SECRET`, claims `{ pid, email, app, ents, iat, exp }`, 2-minute expiry.
   No purchase needed; the app decides what `ents` unlocks.
3. App Worker verifies locally (HMAC, expiry, `app`, single use), upserts the parent by `pid`, mirrors entitlements,
   issues its own session (baca: 30 days).
4. **Refresh:** when access is checked, baca re-asks `POST /api/apps/entitlements` at most once a minute per parent
   (`HUB` service binding, HMAC header, `iat` within 60 s). Hub down or slow (>3 s): stored access stands.

## admin-hub

Read-only owner dashboard (`/api/{me,overview,apps,parents,orders}`). Binds `ID_DB` (id-hub) and `BACA_DB` (baca),
`SELECT` only, owns no schema. Mock orders labelled, not counted as revenue. Access at the edge plus
`workers/src/access.ts` verifying the Access JWT (certs, AUD, issuer, expiry, email allowlist), fail closed.
No grant/revoke/refund actions.

## Product apps

- **baca:** sales page at `/`, game at `/app/`. Content per world from `GET /api/content/:world` only with `baca-full`
  (`Vary: Authorization`); demo always bundled. Guest progress in localStorage; signed-in parents auto-sync to
  `/api/sync` (whitelisted fields). PWA precaches the app and keeps `/api/content/*`, so paid parents can play
  offline. 991 recordings in R2 at `/api/audio/<key>.mp3`, off in production (`VITE_AUDIO_BASE` unset → device TTS).
  Export and cascade delete in the parent area. Detail: `baca.sahmura.win/docs/ARCHITECTURE.md`.
- **qalqalah:** Quran text from Tanzil (Uthmani), Amiri font self-hosted. Teacher signs in at `/guru` (one
  `ADMIN_PASSWORD`, 12 h cookie, rate limited); students join by class code + optional PIN. D1 `classes`, `attempts`.
  Cron deletes classes idle for 365 days.
- **ulangkaji:** drills and timed papers. Parent password → parent session; same password pairs a device; kid picks
  name + PIN. HMAC-signed cookies (`SESSION_SECRET`). Content in `content/**/*.json` → seed SQL; answers never reach
  the client before submit; re-seed never overwrites a parent-edited part. Public certificate verify URL.
- **hadis:** read 40 Hadith an-Nawawi aloud in turns, 5 a day. `SETUP_KEY` creates a family; join link gives a
  revocable hashed device cookie. Readings are events (undo sets `undone_at`); dates in Asia/Kuala_Lumpur. Client polls
  `/api/state` ~3 s; "next" uses optimistic concurrency.
- **jejak-quran:** plain JS PWA, no build, IndexedDB with JSON export/import, service worker caches shell + Tanzil data.
- **kehadiran:** guardians report absence via a form link; teacher gets a daily list for IDMe and a Telegram
  reminder. Pure rules in `Domain.js` (tested under Node). Decisions in `kehadiran/docs/adr/`.

## Data ownership

| Data | Owner | Copies |
|---|---|---|
| Parent identity, orders | id-hub | baca keeps `parents(id = pid, email)` |
| Entitlements | id-hub | baca mirrors `baca-full` (sign-in + ≤1/min refresh) |
| Children, progress | each product app | — |
| Classes/attempts, family readings, kids/reports | qalqalah, hadis, ulangkaji | — |
| Quran reading history | user's device | user's JSON export |

Migrations live in each app's `database/migrations/` and run in the release workflow. Migrate before deploying a
Worker that reads a new column. Session and device tokens are stored only as SHA-256 hashes.

## Security

- Sign-in tokens: HMAC-SHA256, 2 min, single use, `app` must match, return URL prefix-checked.
- Sessions: id-hub, baca: opaque hashed tokens. qalqalah, ulangkaji: HMAC-signed cookies. hadis: hashed device cookies.
- Shared-password apps (qalqalah, ulangkaji): constant-time compare, per-IP rate limits.
- Ad pixels (GTM, Meta) only on baca sales pages and id-hub checkout success, never in games.
- Secrets via `wrangler secret put`, never in a repo; frontends hold none.

| Worker | Secrets |
|---|---|
| id-hub-api | `SSO_SECRET`, `TURNSTILE_SECRET`, `RESEND_API_KEY`, `TOYYIBPAY_SECRET_KEY`, `TOYYIBPAY_CATEGORY_CODE` |
| misi-baca-lancar-api | `SSO_SECRET` (same value as id-hub) |
| qalqalah-api | `ADMIN_PASSWORD` |
| ulangkaji | `ADMIN_PASSWORD`, `SESSION_SECRET` |
| hadis | `SETUP_KEY` |
| GitHub repos | `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`; variable `TURNSTILE_SITE_KEY` (id-hub) |

## Tooling

Bun, TypeScript, Vite, React 19. Tests: Vitest; Worker tests (baca, id-hub: bun:sqlite as D1; ulangkaji, hadis:
workerd via `@cloudflare/vitest-plugin`); Playwright e2e with mocked API; content validators. Dev servers:
`.claude/launch.json`. Logs: Cloudflare dashboard; `/api/health` per API; no alerting.

## Risks and debt

| Risk | Action |
|---|---|
| A refund doesn't revoke access | Revoke on refund (today: delete the entitlement in id-hub D1; baca follows within a minute) |
| One shared `SSO_SECRET`, set by hand | Per-app keys with a key id when a second paid app arrives |
| No monitoring or alerting | Worker error notifications; uptime check on `/api/health` |
| Read-only admin; support means D1 edits | Audited admin write actions |
| Meta `Purchase` is browser-only | Conversions API from the ToyyibPay callback (id-hub STATUS) |
| Abandoned checkouts stay `pending` | Cron cleanup |
| No real-iPhone pass; WebKit fails locally | CI WebKit runs; one manual iPhone pass |
| baca recorded audio off | Owner decision + release with `VITE_AUDIO_BASE` |
| baca content and KSSR mapping not educator-reviewed | Review before scaling ads |
| Patterns copied across apps (crypto, rate limits, install banner) | Extract a package at the fourth copy |
| Local Node 22.7 < wrangler's 22.12 | Upgrade Node |
