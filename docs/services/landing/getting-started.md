# Getting started — landing

## Prerequisites

- Node.js >= 18 (dev server only — no build/bundle step).

## Run locally

```sh
git clone git@github_xhevops:space-console/landing.git
cd landing
npm install      # installs the dev server only
npm run dev      # live-server on http://localhost:5175 (auto-reload)
```

It runs on **:5175** so it can sit alongside the launcher (`:5173`) and the
controller (`:5174`) during local testing.

## Useful commands

| Command | Description |
| --- | --- |
| `npm run dev` | Live-reloading dev server on :5175. |
| `npm start` | Plain static serve on :5175 (no reload). |
| `npm run lint` | ESLint over `assets/js` and `scripts`. |
| `npm run build` | **CI-only** cache-bust stamp → `_dist/`. |

Unlike the app repos, the stamp versions the **stylesheet** as well as the
scripts. A landing page is mostly CSS, and a stale cached sheet is the most
visible way for a redeploy to look broken.

## Recapturing the screenshots

Everything in `assets/img/` and `assets/thumbs/` is a real capture of the
running console — no mockups, no retouching. When the console's UI changes
materially, **recapture rather than edit**, so the page can't promise something
the product doesn't do.

Serve the whole workspace on one origin, then drive it with a headless browser:

```sh
cd web-api && npm run serve:app       # STATIC_DIR=.. PORT=8000
```

Two details make the captures production-accurate rather than dev-looking:

1. **Launch the browser with a host-resolver rule** so the launcher's own
   `location.host` readout renders the real hostname:

   ```
   --host-resolver-rules=MAP space-console.onrender.com:80 127.0.0.1:8000
   ```

   then browse `http://space-console.onrender.com/game-launcher-web/`. Nothing
   is edited afterwards — the page really did render that.

2. **Join real controllers.** Open extra browser contexts on
   `/game-controller/`, fill `#nameInput` and `#codeInput` with the code read
   from the TV's `#roomCode`, and click `.join__btn`. Genuine seats then appear
   in the roster and in the in-game HUD — that HUD shot is the page's proof for
   *scan to rejoin mid-game*.

Game tiles are `[data-game-id="<id>"]`; `Escape` returns to the menu.

> The room code is regenerated every session, so after recapturing, **re-sync
> the code baked into the page copy** to whatever the new screenshots show. It
> appears in the hero pad, the join chip, the showpiece pad, the finale cells,
> the image alt text, and the pseudo-QR seed in `assets/js/site.js`.
