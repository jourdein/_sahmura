# STATUS — workspace index

Updated 2026-12-24. One line per app: live version and the top open item. Details live in each app's own
`STATUS.md`; open only the one for the app being worked on. Keep this file an index, never a copy of app details.

| App | Live | Top open item |
|---|---|---|
| baca.sahmura.win | v2.6.1 | Play the upright demo on a real phone from a Facebook link; confirm v2.4.0 access refresh live; fix checkout losses before Meta round 3 |
| id-hub | v0.10.0 | Read checkout steps in Meta round 3; Meta Conversions API next |
| admin-hub | v0.2.3 | None |
| hadis | v1.2.0 | Ustaz's review of drafts 2, 14, 18 (reader is public); check install banner on a real phone |
| ulangkaji | v0.3.0 | Check install banner on a real phone |
| qalqalah.sahmura.win | v1.0.3 | Turn the guru password back on (teacher page temporarily open) |
| sahmura.win (landing) | no version (deployed by hand 2026-12-23) | Swap "Belum dibuka" for a link when ulangkaji opens to the public |
| quran-recitation-tracker (jejak-quran) | v1.4.0 | Purge the Cloudflare cache for the old README/CHANGELOG/spec `.md` URLs, or check they are gone after 2026-12-31 |
| audio-tts, kehadiran | — | no STATUS.md yet |

## Cross-app

- **Use sahmura.my, not sahmura.win (owner, 2026-12-19, later)**: move remaining `.win` references (folder names such as
  `baca.sahmura.win/`, docs, copy) to `.my`. Not started; scope to agree first. Keep the `.win` redirect routes (`CLOUDFLARE.md`).
- **Stale draft**: id-hub v0.7.0 is superseded by v0.10.0; don't publish it (it could roll id-hub back).
- **Workspace repo** is on GitHub as `jourdein/_sahmura` (private; tracks only the shared files in `.gitignore`).
  Whether the live sahmura.win landing page shows the registered business name in its footer depends on how
  sahmura.win is deployed (not checked).
- **Install banner** is a copied component in hadis and ulangkaji; keep them in step. baca has none.

## Format for every STATUS.md

Sections: **Live now** (version, what's true in production), **Open** (numbered, next first), **Notes / Gotchas**
(durable facts a new session needs). On session end, overwrite stale lines and remove finished items: shipped work
goes to CHANGELOG.md; older notes stay in git history. Aim for under ~80 lines.
