# ape-studio.github.io — forwarder

Not the website. The APE Studios website is `APE-Studio/website`, served at
https://apestudios.app.

Until 2026-12 the website repo was called `legal`, so old app builds and store
listings link to `https://ape-studio.github.io/legal/<path>`. GitHub stops serving
a project's Pages path after a rename, so this org Pages site answers `/legal/…`
instead and forwards every page to `https://apestudios.app/<path>`:

- `legal/<path>/index.html` — one stub per site page that existed at the rename
  (instant redirect, canonical, noindex).
- `404.html` — any other path: `/legal/x` → `apestudios.app/x`, anything else → home.

Keep it while any installed build or store listing may still use the old links.
Ticket: APE-Studio/ape-brain#122.
