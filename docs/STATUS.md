# STATUS — workspace

## Session 2026-12-07/08 (cross-app)

Draft GitHub Releases waiting to be **published** (publishing deploys; drafts don't):
id-hub v0.7.0 (sidebar dashboard), admin-hub v0.2.3 (favicon), qalqalah v1.0.2 (favicon),
hadis v1.1.0 (install + update banners, avatar fade), ulangkaji v0.3.0 (install banner, hourly update check).
Details in each app's `STATUS.md`.

- **baca PWA finding**: baca's service worker is install-only (no caching), so an installed baca needs internet;
  offline it shows the browser's offline page. Real offline play would need app-shell caching plus queued progress
  writes. No install banner was added to baca.
- **Install banner** lives as a copied component in hadis and ulangkaji (`src/components/InstallBanner.tsx`);
  keep them in step if one changes.
