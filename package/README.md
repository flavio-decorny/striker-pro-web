# Striker Pro 11v11

A football game you can play in a browser: React 19 for the interface, a custom Three.js
renderer and match engine for the pitch. Eleven a side, arcade pace, no install.

**Play it now:** <https://flavio-decorny.github.io/striker-pro-web/>
**One file, no server:** [`striker-pro.html`](striker-pro.html) — the whole game in a single HTML
file, works offline from a USB stick or `file://`.
**New to it?** [`HOW-TO-PLAY.md`](HOW-TO-PLAY.md) has the controls for every device and what each
screen does. [`CHANGELOG.md`](CHANGELOG.md) is the history.

---

## What it is

- **Eleven a side on a 105 × 68 m pitch**, with a match engine that owns the simulation:
  per-limb articulated collision, a damped-wave goal net, an AI that reads the scoreline, the
  clock, possession and the zone of play.
- **62 clubs across 11 leagues**, each with its own palette, ratings, shape and generated crest.
- **Modes:** Quick Match, Career Mode (create a pro, tiers, transfers, quick-sim), six 1v1
  formats (Classic, Golden Goal, First to 3, Time Attack, Skills Duel, Attack vs Defence), Free
  Kick and Penalty duels, online rooms for 1v1, 2-player co-op and 2v2, local 2P and local
  four-player 2v2, and a 3v3 mini-pitch.
- **Keyboard, gamepad and touch**, including a floating stick and action cluster for iPad.
- **A broadcast presentation layer:** walkout, score bug, goal card, instant replay, highlights
  and man of the match.
- **Accounts:** on the Node server you sign in with an email and your progress syncs per field;
  in the single file you get device-local accounts instead.
- **English or French**, everywhere the interface speaks — detected from the browser on first
  run, remembered per account on the device, switchable in the pause menu. Club, player and
  league names stay as they are, and so do the commentary barks.
- **A real mixer:** music, effects and commentary each have a fader and a mute, and the music
  beds (lobby, match tension, celebration) are generated in code and crossfade on transitions.
- **A quality rung you can pin:** Auto, Full, Balanced or Performance, with the rung and the
  frame times it is really getting shown in the pause menu.

## Requirements

Node 20.19 or newer (or 22.12+), which is what Vite 8 requires. There is no `GEMINI_API_KEY`, no
`.env` and no external service to configure — the game is self-contained.

```bash
npm install
```

## Run it

```bash
npm run dev          # http://127.0.0.1:3000 — the game plus the match/account server
```

The server binds `0.0.0.0`, so a tablet on the same Wi-Fi can open
`http://<your-lan-ip>:3000` and play with touch controls.

Production mode, same port, serving the built `dist/`:

```bash
npm run build && NODE_ENV=production npx tsx server.ts
```

## Checks

```bash
npm run lint         # tsc --noEmit
npm test             # 243 tests, node:test via tsx
npm run build        # vite build → dist/
```

All three are green at `v1.0.0`.

## The single file

```bash
node scripts/build-standalone.mjs    # → striker-pro.html (~2.4 MB)
```

The script inlines the bundle, the styles, the webfont subsets and the favicon, refuses to write
output that still references the network or a separate asset, and fails if an inlined bundle
would be truncated by a `</script>` inside it.

What the file cannot do, because nothing is behind it: **online rooms** and **cloud accounts**.
The game says so where it matters — the online tab answers "Unable to reach the match server"
and sign-in says "No backend on this host (static build)".

## Publishing

`DEPLOY.md` is the runbook. The short version: the private repo `striker-pro` is the source of
truth, and the public repo `striker-pro-web` holds only the built site at its root, served by
GitHub Pages. `vite.config.ts` sets `base: './'` so the same `dist/` works under the Pages subpath
and at the root of `server.ts`; do not switch to an absolute base, it breaks one or the other.

## Where things live

```
src/App.tsx            screens, HUD and the lobby, wired to the engine
src/game/engine.ts     the match: simulation, renderer, camera, set pieces
src/game/clubs.ts      the roster — one record per club, crests generated from the id
src/game/duelFormats.ts  the six 1v1 formats and their single win condition
src/game/netcode.ts    protocol, room state machine, interpolation, guest prediction
src/game/collision.ts  articulated colliders and swept ball contact
src/game/broadcast.ts  walkout, replay, highlights — pure, tested
src/game/i18n.ts       the string catalogue: English and French, typed
src/game/audioMix.ts   the three audio buses and their stored mix
src/game/musicBeds.ts  the procedural match and celebration beds
src/game/qualityMode.ts  quality detection, the pin, and the early verdict
src/components/        broadcasts overlays, career hub, touch controls, tutorial, panels
server.ts              static host + WebSocket match server + account API
scripts/build-standalone.mjs  the single-file build
tests/                 node:test suites, one per subsystem
```

## Licence and content

Clubs are affectionate parodies ("FC Barca", "Real Madri", "Bayern M", "Paris SG") rather than
licensed marks, and the squads are fictional.
