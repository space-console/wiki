---
_layout: landing
_disableToc: true
_disableAffix: true
_disableContribution: true
title: TODO / Backlog
---

<div class="mc mc--log" aria-label="Mission log and backlog">

<div class="log-head">
  <div>
    <h1 class="log-head__title">Mission Log</h1>
    <p class="log-head__sub">Outstanding setup + backlog · space-console fleet</p>
  </div>
  <div class="meter" role="img" aria-label="Deploy setup 5 of 5 complete">
    <div class="meter__label"><span>Deploy setup</span><b>5 / 5 ONLINE</b></div>
    <div class="meter__track"><div class="meter__fill" style="width:100%"></div></div>
  </div>
</div>

<section class="mc-section" aria-label="Deploy infrastructure">
  <h2 class="mc-h2"><span class="mc-h2__idx">01</span> DEPLOY INFRASTRUCTURE</h2>
  <p class="hud__role" style="margin:-0.6rem 0 1.2rem">One-time admin settings the CI can't set itself — all applied to <b>game-launcher-web</b>, <b>game-controller</b>, and <b>wiki</b> via <code>gh api</code> (free, because the repos are public).</p>

  <div class="task task--done">
    <span class="task__box">✓</span>
    <span class="task__body"><b>Pages source</b> → <code>gh-pages</code> / <code>(root)</code>, <code>build_type=legacy</code>. <span class="chip chip--ok">online</span></span>
  </div>
  <div class="task task--done">
    <span class="task__box">✓</span>
    <span class="task__body"><b>Branch protection</b> on <code>main</code> — requires a PR + the <code>build</code> check; <code>strict=false</code>, <code>enforce_admins=false</code> so an admin can still bypass. <span class="chip chip--ok">online</span></span>
  </div>
  <div class="task task--done">
    <span class="task__box">✓</span>
    <span class="task__body"><b>Auto-merge</b> — PRs self-merge once the <code>build</code> check is green (<code>gh pr merge --auto --squash</code>). <span class="chip chip--ok">online</span></span>
  </div>
  <div class="task task--done">
    <span class="task__box">✓</span>
    <span class="task__body"><b>Squash-only merging</b> — merge-commit + rebase disabled; every PR lands as one commit. <span class="chip chip--ok">online</span></span>
  </div>
  <div class="task task--done">
    <span class="task__box">✓</span>
    <span class="task__body"><b>Auto-delete head branches</b> on merge (the cleanup job is a backstop). <span class="chip chip--ok">online</span></span>
  </div>
</section>

<section class="mc-section" aria-label="Fleet wiring status">
  <h2 class="mc-h2"><span class="mc-h2__idx">02</span> FLEET WIRING STATUS</h2>
  <div class="board-wrap">
    <table class="board">
      <thead>
        <tr><th>Service</th><th>Pipeline</th><th>Pages</th><th>Protection</th><th>Auto-merge</th></tr>
      </thead>
      <tbody>
        <tr><td>game-launcher-web</td><td><span class="dot"></span></td><td><span class="dot"></span></td><td><span class="dot"></span></td><td><span class="dot"></span></td></tr>
        <tr><td>game-controller</td><td><span class="dot"></span></td><td><span class="dot"></span></td><td><span class="dot"></span></td><td><span class="dot"></span></td></tr>
        <tr><td>wiki</td><td><span class="dot"></span></td><td><span class="dot"></span></td><td><span class="dot"></span></td><td><span class="dot"></span></td></tr>
      </tbody>
    </table>
  </div>
</section>

<section class="mc-section" aria-label="Pending directives">
  <h2 class="mc-h2"><span class="mc-h2__idx">03</span> PENDING DIRECTIVES</h2>

  <div class="logentry logentry--done">
    <span class="logentry__tag">P1 ✓</span>
    <span class="logentry__body"><b>Real transport — WebRTC P2P.</b> Done. <code>PlayerSession.connect()</code> (launcher = hub/answerer, one peer per phone) and <code>ControllerSession.connect()/send()</code> (controller = offerer) now open a real <b>WebRTC DataChannel</b>; intents flow phone→TV peer-to-peer. The new <b>web-api</b> service is a thin signaling relay (SDP/ICE) keyed by room code. Verified end-to-end in a browser. See <a href="services/web-api/architecture.md">web-api / transport architecture</a>.</span>
  </div>
  <div class="logentry logentry--done">
    <span class="logentry__tag">P2 ✓</span>
    <span class="logentry__body"><b>Persistent game shell.</b> Done. The launcher now loads a game into a full-screen <b>iframe shell</b> instead of navigating away, so the page — and its live WebRTC controller links — <b>survive launch</b>. Controller intents are relayed into the running game over <code>postMessage</code> (<code>sc:intent</code>), injected through each game's shared <code>Input</code> layer with no per-game change; <b>Back</b> returns to the menu still connected. Verified with two clients on one machine. (Phone-over-LAN play depends on direct P2P succeeding — see <b>P5</b>.)</span>
  </div>
  <div class="logentry logentry--done">
    <span class="logentry__tag">P3 ✓</span>
    <span class="logentry__body"><b>Per-game controller UX — Phase 1.</b> Done. A <b>control-profile system</b> lets each game declare the phone controls it wants: <code>Controls.define({profile, buttons:[{id,label,hold?}]})</code> posts to the launcher shell, which relays the layout to every phone over the DataChannel; the controller renders it dynamically (d-pad, or labeled buttons, with <code>hold</code> for held controls), bottom-anchored for thumbs. <b>9 games</b> got tailored controls: pinball (flippers), minesweeper (Flag), icy-tower &amp; bubble-trouble (movement), blackjack, slots, video-poker, flappy-bird, space-tower — most as pure <code>Controls.define</code> with no game-logic change. Also added <b>scan-to-join</b>: the launcher shows a QR (encoding the controller URL + room code) the phone scans to auto-join. <b>Remaining:</b> Phase 2 <code>pointer</code> profile (phone as trackpad) for fruit-ninja / candy-crush, and richer card-game buttons (poker Fold/Call/Raise, uno, ludo, bridge).</span>
  </div>
  <div class="logentry">
    <span class="logentry__tag">P4</span>
    <span class="logentry__body"><b>Game catalog source</b> — <code>games.js</code> is now wired to the real <a href="services/games/index.md">games</a> collection (30 games, sibling Pages paths) but is still a static module; decide if/when it moves to an API / CMS (could be served by <b>web-api</b>).</span>
  </div>
  <div class="logentry">
    <span class="logentry__tag">P5</span>
    <span class="logentry__body"><b>Public multiplayer deploy.</b> Connectivity is <b>solved for dev</b> and verified with a real iPhone as controller. Three fixes made it work: (1) signaling binds <b>IPv4 <code>0.0.0.0</code></b> (the default was IPv6-only, unreachable by LAN phones); (2) <code>web-api</code> can serve the app <b>and</b> the WebSocket <b>same-origin on one port</b> (<code>STATIC_DIR</code> → <code>npm run serve:app</code>) — needed because iOS Safari only lets a page reach its own origin host:port, so cross-port signaling and a local TURN are unreachable from a phone; clients now default signaling to the page origin; (3) a <b>public TURN</b> (free-tier) relays when direct P2P fails (iOS mDNS / cross-network). <b>Still needed for an always-on public URL</b> a friend can use off-LAN: host <code>web-api</code> on a public host with <b>wss://</b> (e.g. Render, or the college box) + our own <b>coturn</b>. GitHub Pages serves the static app but has no signaling/TURN, so Pages alone isn't playable; a dev cloudflared tunnel works only when the host network allows it. See <a href="services/web-api/architecture.md">web-api / transport architecture</a>.</span>
  </div>
  <div class="logentry">
    <span class="logentry__tag">P6</span>
    <span class="logentry__body"><b>Stats + same-screen multiplayer.</b> <b>Framework shipped.</b> <b>web-api</b> now also runs a small <b>SQLite</b> stats store (<code>better-sqlite3</code>, single file, on the same port as signaling): <code>POST /api/play|score|result</code> and <code>GET /api/leaderboard|stats</code> track <b>which games get played</b>, <b>high scores</b>, and <b>2-player results</b>. The launcher fires fire-and-forget beacons; games report via a shared <code>Stats</code> helper (<code>sc:gameover</code> postMessage) — no network code in games. <b>Two phones now share one screen from the same room QR</b>: the launcher assigns stable seats (P1/P2), tags each relayed intent with its seat, and a shared <code>Roster</code> feeds player <b>names</b> into games for turn labels ("VET's turn (X)"). Controllers enter a name on join (persisted). A dropped player <b>rejoins mid-game</b> via an in-game QR/roster overlay and <b>keeps their seat</b> (matched by name); the <b>lead</b> player (P1) drives the menu &amp; switches games and is <b>promoted</b> to the next player if they leave; local/remote <b>Back</b> now reliably returns to the game grid with the session intact. First real 2-player game: <b>tic-tac-toe</b>. <b>Remaining:</b> roll real 2-player out to the other multiplayer-capable games (chess, checkers, scrabble, space-tower, tic-tac-boom); single-player games stay solo by decision. See <a href="services/web-api/architecture.md">web-api / stats store</a>.</span>
  </div>
</section>

</div>

## Admin CLI reference

The infrastructure settings above were applied with `gh` (requires admin auth):

```sh
# per repo, with R=space-console/<repo>
gh api -X PATCH repos/$R -f allow_squash_merge=true \
  -f allow_merge_commit=false -f allow_rebase_merge=false \
  -f allow_auto_merge=true -f delete_branch_on_merge=true
# branch protection requiring the build check (job name: "build")
gh api -X PUT repos/$R/branches/main/protection \
  -f 'required_status_checks[strict]=false' \
  -f 'required_status_checks[contexts][]=build' \
  -f 'enforce_admins=false' \
  -f 'required_pull_request_reviews=' -f 'restrictions='
```
