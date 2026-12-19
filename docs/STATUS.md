# STATUS — workspace index

Updated 2026-12-18. One line per app: live version and the top open item. Details live in each app's own
`STATUS.md`; open only the one for the app being worked on. Keep this file an index, never a copy of app details.

| App | Live | Top open item |
|---|---|---|
| baca.sahmura.win | v2.5.0 | Confirm v2.4.0 access refresh live; then Meta round 2 |
| id-hub | v0.9.0 | Check pending ToyyibPay bills; Meta Conversions API next |
| admin-hub | v0.2.2 | Publish v0.2.3 draft |
| hadis | v1.1.0 | Check install banner on a real phone; public reader on main (unreleased), needs licence check before release |
| ulangkaji | v0.2.0 | Publish v0.3.0 draft |
| qalqalah.sahmura.win | v1.0.1 | Publish v1.0.2 draft |
| audio-tts, kehadiran, quran-recitation-tracker, sahmura.win | — | no STATUS.md yet |

## Cross-app

- **Use sahmura.my, not sahmura.win (owner, 2026-12-19, later)**: move remaining `.win` references (folder names such as
  `baca.sahmura.win/`, docs, copy) to `.my`. Not started; scope to agree first. Keep the `.win` redirect routes (`CLOUDFLARE.md`).
- **Unpublished drafts**: admin-hub v0.2.3, ulangkaji v0.3.0, qalqalah v1.0.2 (publishing deploys).
- **Workspace repo** is on GitHub as `jourdein/_sahmura` (private; tracks only the shared files in `.gitignore`).
  Whether the live sahmura.win landing page shows the registered business name in its footer depends on how
  sahmura.win is deployed (not checked).
- **Install banner** is a copied component in hadis and ulangkaji; keep them in step. baca has none.

## Format for every STATUS.md

Sections: **Live now** (version, what's true in production), **Open** (numbered, next first), **Notes / Gotchas**
(durable facts a new session needs). On session end, overwrite stale lines and remove finished items: shipped work
goes to CHANGELOG.md; older notes stay in git history. Aim for under ~80 lines.
