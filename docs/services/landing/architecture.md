# Architecture — landing

A single static page (`index.html`) with one stylesheet and one ES module in
`assets/`. No framework, no bundler, no runtime dependencies — Google Fonts is
the only external request.

```
index.html
assets/css/site.css     one sheet, tokens at the top
assets/js/site.js       reveals, the controller morph, the diagram loop
assets/img/             product screenshots (real captures)
assets/thumbs/          one poster per game (33)
assets/icons/icon.svg   the product mark
```

## Sections

| # | Section | What it has to land |
| --- | --- | --- |
| 1 | Hero | the TV and the phone both visible in the first screen, connected by the live link |
| 2 | Proof strip | 33 games · 6 categories · 0 downloads · 4 players · 1 scan |
| 3 | How it works | open it on the TV → scan the code → play |
| 4 | The controller reshapes itself | the pad is different for every game |
| 5 | The library | 33 games is a lot; the page should feel abundant |
| 6 | Under the hood | the signaling service introduces the peers, then steps out |
| 7 | Built for a room | roster & seats, rejoin, 2-player, scores, 10-foot UI |
| 8 | Closing CTA | one button |

## Art direction

"Deep Space Broadcast" — near-black field, enormous display type, asymmetric
composition, blue→violet light pooling behind key elements the way a screen
lights a wall. Cyan is reserved for what matters: the room code, the live link,
focus rings. Palette and mark are inherited from the console itself, so the page
feels like the product.

The **signature idea is that the peer-to-peer link is alive on the page** — an
animated connection travelling phone → TV that recurs in the hero, the
how-it-works rail, the controller showpiece, and pays off in the under-the-hood
diagram. It exists to make one claim legible at a glance: *your press goes
straight to the screen.*

## The interactive pieces (`site.js`)

| Piece | Behaviour |
| --- | --- |
| Scroll reveals | one `IntersectionObserver`, unobserved after firing — never a scroll handler doing layout reads |
| Controller morph | five chips swap the hand-built CSS phone between the menu d-pad, pinball's held flippers, Minesweeper's Reveal/Flag, Blackjack's four buttons, and a landscape analog driving pad for RC Rush; a mono readout shows what that game *declared*. Auto-cycles on first view, hands over permanently on first interaction |
| Hood diagram | a two-phase loop: dashed handshake arcs through the signaling box, then the direct DataChannel snaps in and the box dims to idle |
| Beam packets | SMIL along a path; the SVG clock is paused off-screen |

Everything animates on `transform` / `opacity` only.

## Accessibility and motion

`prefers-reduced-motion: reduce` parks every animation on a **truthful final
state** rather than simply freezing it: the diagram settles on the direct-link
phase with signaling idle, marquees become plain scrollable rails, packets are
hidden outright so no dot is stranded mid-path, and the showpiece rests on the
menu pad with its readout populated.

The chips are real `<button>`s with `aria-pressed` and a live-region caption;
every interactive element keeps a visible focus ring. Body text measures 7–8:1
contrast, mono micro-labels 11–13:1.

## Imagery

Every screenshot is a capture of the running console, including a launcher shot
with three controllers genuinely joined and an in-game HUD showing the rejoin QR
with every seat. See [Getting started](getting-started.md) for how to recapture.

## Deploy

The Pages pipeline is the org standard (`main` → site root, feature branches →
`/preview/<slug>-<hash>/`). In production the site is served by **web-api**,
which clones `landing#gh-pages` into its static tree and redirects the bare
domain to `/landing/` — see [web-api](../web-api/index.md).
