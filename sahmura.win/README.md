# sahmura.win (landing for sahmura.my)

Landing page for the root domain: what Sahmura is, links to each public app, and the support contact.
Plain static HTML in `public/` (no build step). Account conventions: `../CLOUDFLARE.md`.

- Run locally: `preview_start sahmura-landing` (or `cd public && python3 -m http.server 4322`).
- Deploy: `/opt/homebrew/bin/wrangler deploy --config wrangler.toml` — creates the `sahmura-landing` Worker
  and its custom domains: `sahmura.my` + `www.sahmura.my` (primary) and the `.win` pair (redirects to .my).
- When a new app goes public, add an `<article class="app">` block in `public/index.html` with its own `--tint`.
- Apps that are live but locked to one family (hadis, ulangkaji) show `<p class="soon">Belum dibuka</p>` instead of the
  `.go` link. Swap it for the link, and drop "Kini digunakan secara tertutup", when the app opens to the public.
