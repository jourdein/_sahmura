# Workspace instructions

## Where to look (read only what the task needs)

- `docs/STATUS.md`: one line per app (live version, top open item). Then the app's own `STATUS.md`.
- `docs/ARCHITECTURE.md`: how the apps fit together (hub, SSO, payments, data, risks). `CLOUDFLARE.md`: account and deploy conventions.
- Per app: `CLAUDE.md` (auto-loaded), `STATUS.md` (current state), `CHANGELOG.md` (shipped). Files marked
  "Historical document" (AGENT.md, dated design docs and build plans) are past context: open them only when asked or
  when a past decision matters. Older STATUS notes are in git history.
- Keep STATUS files short: sections Live now / Open (numbered) / Notes. Overwrite stale lines; shipped work goes to
  CHANGELOG.md; no dated session diaries. Update the app's row in `docs/STATUS.md` too.

## Never read `my-temp/`

`my-temp/` is a private scratch folder. Do not read, list, search, open, or summarize anything inside it.

This holds even when a request covers the whole workspace, such as "check all apps in _sahmura", "review everything in this folder", or "search the project for X". Treat `my-temp/` as if it does not exist:

- Leave it out of `ls`, `find`, `grep`/`rg`, glob patterns, and subagent briefs (for example, add `--exclude-dir=my-temp` or `-not -path './my-temp/*'`).
- Do not mention or describe its contents.
- Only open a file there if the user names that file explicitly in their own message.

## Every app: own git repo, version number, release deploys

Standard for every app folder in this workspace (pattern from `baca.sahmura.win` and `id-hub`):

- Each app is its own git repo (`git init` when the folder is created); GitHub `jourdein/<repo>` (private).
- Version is semver in `package.json`, injected at build time through `vite.config.ts` `define` as
  `__APP_VERSION__`, and shown in-app (settings screen or a corner).
- Every release: bump `version`, add a `CHANGELOG.md` section, commit, tag `vX.Y.Z`, publish a matching
  GitHub Release.
- Publishing the Release triggers `.github/workflows/release-deploy.yml`: verify job (install, typecheck,
  validate content if any, unit + worker tests, build, e2e) → deploy job (`production` environment,
  `CLOUDFLARE_API_TOKEN` / `CLOUDFLARE_ACCOUNT_ID` secrets, applies D1 migrations, `wrangler deploy`). Draft
  releases don't deploy; pre-releases are tested only. The deploy job refuses to run while `wrangler.toml` has
  a placeholder D1 `database_id`.
- Deploys go through releases, not by hand.

## Work in a single agent

Do all work in the main session: implementation, plan execution, reviews and research. Do not dispatch subagents (no subagent-driven development, no parallel agents, no reviewer agents) unless the user asks for one in that request. Subagents start cold and re-read the same code, which uses up the session allowance quickly.

- Execute plans inline (executing-plans style), task by task.
- Run the tests yourself and do a self-review instead of a reviewer subagent.
- If a skill or a plan header says to use subagents, this rule takes precedence.
