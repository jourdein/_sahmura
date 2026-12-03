# sahmura.win

Landing page for the root domain: what Sahmura is, links to each public app, and the support contact.
Plain static HTML in `public/` (no build step). Account conventions: `../CLOUDFLARE.md`.

- Run locally: `preview_start sahmura-landing` (or `cd public && python3 -m http.server 4322`).
- Deploy: `/opt/homebrew/bin/wrangler deploy --config wrangler.toml` — creates the `sahmura-landing` Worker
  and the `sahmura.win` + `www.sahmura.win` custom domains.
- When a new app goes public, add an `<article class="app">` block in `public/index.html` with its own `--tint`.
