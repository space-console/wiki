---
title: landing
---

# landing

The **marketing site** of Space Console: the page that explains the product to
someone who has never seen it — your TV is the console, every phone is a
controller, and there is nothing to install.

It is a sales page, not part of the console. It ships no product code; it links
out to the running [game-launcher-web](../game-launcher-web/index.md) and to the
repos.

Like the app repos it's a **zero-build, zero-backend static site** — one
`index.html`, one stylesheet, one ES module, no bundler. Open `index.html` and
it runs.

- [Getting started](getting-started.md) — run it locally, and recapture its
  screenshots.
- [Architecture](architecture.md) — the sections, the interactive pieces, and
  where the imagery comes from.

Production: <https://space-console.onrender.com/> (the bare domain redirects
here; the page itself is served from `/landing/`).
Pages mirror: <https://space-console.github.io/landing/>
