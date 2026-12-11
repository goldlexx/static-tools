# static-tools

Built, content-hashed static assets for `https://static.goldlexx.ru/` (GitHub Pages, DNS Only in Cloudflare).

- No application source lives here. Files are produced by `goldlexx/image-tools` (workflow `static.yml`)
  at an exact commit and pushed with a write-scoped deploy key.
- `site/portal/assets`, `site/portal/fonts`, `site/portal/legal`: files named by content hash. Releases are
  additive so Service Workers that still reference a previous release keep working.
- `site/portal/releases/<sha>.json` records the source commit and the SHA-256 of every file of that release.
