# Changelog — Striker Pro 11v11

Newest first. Every entry is a shipped change, with the commits it came from in the private
source repo `flavio-decorny/striker-pro`. `v1.0.0` is the first tagged release; it covers all
70 commits made after the delivered baseline (`e398283`, "Baseline: striker-pro 11v11 as
delivered (AI Studio export)").

Known limits are stated at the end.

---

## v1.0.2 — 18 December 2026

### It speaks French, it has a mixer, and it knows when the machine is slow

Three quality-of-life passes on the same game, same feel: nothing in the rules, the physics,
the tuning, the difficulty names, the save shape or the multiplayer protocol changed.

- **The whole interface can be French.** One typed string catalogue (`src/game/i18n.ts`) holds
  every word the game says to a player — lobby, every menu and setting, the tutorial steps, the
  How-to-play panel, the broadcast cards and lower-thirds, the HUD, the account and sign-in
  screens, the errors and empty states, the pause menu and the result screens — in English and
  French. The browser's own language decides on first run (a French browser starts in French),
  the choice is stored per account on this device under its own key so the save document is
  untouched, and it is switchable in the pause menu. Nine data-driven menus (12 strategies,
  5 shot types, 12 celebrations, 5 difficulty tiers and their descriptions) resolve through
  typed key maps, so a missing translation fails `tsc` instead of shipping a hole. The loading
  screen paints before the bundle, so its three lines are translated by a small inline script.
  Deliberately left in English: club, player, league and country names (proper nouns), the
  commentary barks spoken by the speech engine, and key names on the HUD chips (WASD, Shift).
- **Music, effects and commentary are separate.** Three audio buses with their own faders and
  mutes, stored per account, applied with a short ramp so a fader never clicks. Commentary rides
  its own bus through the platform's speech engine and ducks the music while it speaks. Two new
  procedural beds join the lobby groove — a tension loop for open play and a celebration loop for
  goals and the full-time card — all scheduled on a lookahead clock and crossfaded on scene
  changes, so a loop point is inaudible and nothing starts before a user gesture.
  `src/game/audioMix.ts`, `src/game/musicBeds.ts`.
- **A performance mode the owner can pin.** The ladder (high / balanced / performance) already
  stepped itself down on slow frames; it now starts from the renderer itself (a software
  rasteriser starts at the bottom), measures the first seconds honestly and drops at most one
  rung, and reports the rung and the frame times it is really getting. A four-way row in the
  pause menu pins Auto / Full / Balanced / Performance, and the software-GL case is labelled
  instead of silently pretending to be full quality. `src/game/qualityMode.ts`.

Measured: hardware GL (`--use-angle=d3d11`) holds tier **high** with p95 **16.8 ms** and no
frame over 30 ms; with the GPU disabled Chromium falls back to SwiftShader, the game reports
tier **performance** with `softwareGl: true`, and a match still starts and the clock runs. The
fit matrix is unchanged with French active — 320×480 to iPad portrait, zero page scroll, zero
clipped or overlapping controls, every touch target ≥ 44 px (two rows of French celebration
chips were shortened to keep the row height the English has).

Tests: **274** (251 shipped + 10 for the string catalogue, 7 for the audio bus model and 6 for
the quality model — `tests/i18n.test.ts`, `tests/audioMix.test.ts`, `tests/qualityMode.test.ts`).

## v1.0.1 — 18 December 2026

### It behaves like a game in any frame, not like an app in a page

The shell was rebuilt around the fact that a portal decides how big the game is:

- **A loading screen with real milestones.** `index.html` now paints the wordmark and a
  progress bar before the 2 MB bundle is even parsed, and the engine boots in stages
  (`shell → bundle → react → gpu → renderer → world → visuals → shaders → first frame`),
  yielding a frame between each so the bar moves because work finished. The handover is one
  crossfade on the first presented frame — measured 1.25 s on a 320×480 tile and 1.9 s on a
  1280×720 window (the first composer frame compiles every shader; the loader stays up until
  there is a frame behind it). `src/game/bootProgress.ts`, `src/game/bootScreen.ts`,
  `FootballGameEngine.boot()`.
- **The fit system now covers arbitrary frames, down to 320×480.** Two new frame-shape flags on
  `ViewportFit` — `short` (no room for decorative art rows) and `tiny`/`micro` (phone-width
  chrome, or a frame too short to show a full-height panel) — drive the micro tier: a one-row
  stadium bar, a native league picker instead of fourteen 44 px buttons, a paged tactic book and
  a paged pause panel, and an aiming HUD that drops the shot bar while the ultra target is up.
  `src/game/viewportFit.ts`.
- **Aspect-correct camera.** The vertical field of view is derived from a fixed horizontal one,
  so a portrait frame keeps both touchlines and a letterbox strip never goes fisheye.
  `src/game/cameraFraming.ts`.
- **Fullscreen, focus and audio, from inside an iframe.** A fullscreen button in the lobby and
  the match bar (plus `F`, Escape to leave) says so honestly when the embedding page forgot
  `allow="fullscreen"`; a click-to-focus pill appears whenever the frame does not have the
  keyboard; a click-to-unmute pill appears when the browser is still holding the audio context;
  and a match pauses itself when the frame loses focus and resumes when it comes back.
- **Safe areas.** `#root` is inset by the notch and home-bar insets, so the HUD stays inside the
  visible area in landscape and portrait.
- **Portal package.** `npm run portal` builds `dist-portal/striker-pro-portal-<tag>.zip`: the
  built game at the archive root with relative paths, plus `PORTAL.md` (iframe allow list, embed
  snippet, what needs the Node server). `public/embed-test.html` frames the game at 320×480,
  480×800, 960×540 and 1280×720 at once and reports each frame's boot, tier and clock, and
  `games.html` gained size presets for its inline player.

Verified with a Playwright walker at 13 frame sizes (320×480 to 1600×900, plus the iPad set) at
device pixel ratio 1 and 2: no page scroll, no clipped control, no overlapping controls, 44 px
floor on touch profiles, and a real kick-off in every size with the clock advancing
(127/128 then 128/128 stops). Lint clean, 251 tests, build green.

## v1.0.0 — 17 December 2026

### The broadcast layer

- The match now opens, plays and closes like a television broadcast: a pre-match walkout with
  the two line-ups, a score bug strip that carries the clock and possession, a goal card, an
  instant replay from several camera angles, a full-time summary with **man of the match**, and
  a highlights reel. Each new beat returns from the simulation step *before* the sim runs, so
  the ball, the AI, the rules and the clock are untouched. (`5b44304..4b65baa`)
- The presentation logic is a pure, tested module of its own, so the overlay rules can be
  checked without a browser. (`5b44304`)
- The crowd gained an audio vocabulary and the lobby bed got a clean exit. (`af53538`)
- Walkout cards are kept off the compositor's slow path so the intro does not stutter. (`83f8a62`)
- The half-time card owns the top-third band: the in-play toast and the action callout yield to
  it, and the possession strip's dead `LIVE` ternary is gone. (`25f9700`)

### A goal net that behaves like a net, and players that run on their feet

- Every net panel is a cord lattice pinned to the frame and driven by a damped wave equation: it
  bows where the ball hits, rings out, settles, and the ball is caught by the deformed curtain.
  Two collision bugs surfaced while measuring it — one had been throwing the ball out of the
  goal since the contact rewrite. (`fc2f30f`)
- Locomotion was rebuilt as a distance-driven gait with a two-bone foot solve, per-speed-band
  cadence, duty, lift and lean, pelvis height that follows the stance, hip-shoulder
  counter-rotation, head stabilisation and a braking pose. The articulated colliders are sampled
  from the same function the renderer draws, so contact still matches the visible body. (`2f21bfd`)
- The single-file build was regenerated for both. (`00dd2c0`)

### One file to hand over, device accounts, a tutorial, finer surfaces

- `striker-pro.html`: the whole game in one file — bundle, styles, webfonts and favicon inlined,
  no server and no network. Verified from `file://` at four viewports with zero requests beyond
  the file itself. Regenerate with `node scripts/build-standalone.mjs`. (`38769df`)
- The single file carries **device accounts**: email and password, PBKDF2-HMAC-SHA256
  (WebCrypto with a pure-JS fallback verified against Node), several profiles per browser,
  progress per account, nothing in plaintext. They do not sync between devices. (`38769df`)
- A practice **tutorial** whose nine steps each complete only on engine evidence, plus a
  four-tab **How to play** panel in the lobby that fits every iPad size without scrolling.
  (`ef1597c`, `bb3254f`)
- Server sign-in switched to **email as the identity** (display name stays a nickname), with
  duplicate refusal, five-failures-per-identity lockout and an honest answer on password reset:
  there is no mail provider. (`d0926c7`)
- A further level of surface detail on turf, ball, net, kit and the goal frame, behind one
  detail flag. (`8b34a09`)
- Two failure modes that only bite iOS Safari were budgeted and preflighted: the drawing buffer
  is capped and a refused WebGL2 context now reports itself instead of showing a dead page.
  (`d3dce76`)

### Embed mode and the games page

- `index.html?embed=1` fills its iframe, locks the page against scrolling and reports its height
  to a cooperating host page. (`a0d1ee2`)
- `games.html` is a games page that plays the game inline: a card per game, an inline player
  with fullscreen / new tab / close, and a copy-paste snippet for embedding a single game. Its
  card list is one array at the top of the file. It ships inside the build, so it is published
  with the game. (`f895693`)

### Accounts, four seats at once, and more of everything

- **62 clubs across 11 leagues**, each placed in a career tier, with per-club keeper kits, a
  finer net with a longer ripple, glazed dugouts and four pitch-side photographers whose flashes
  fire on goals. **Twelve celebrations** (six new). (`33c13c2`)
- Rooms and the engine now count **seats** rather than two chairs: 1v1 is two seats, co-op is two
  blue seats, online 2v2 seats four humans in one room, and **local four-player 2v2** gives each
  seat its own key group, pad or touch stick. Four seats steer four distinct players. (`0667cea`)
- The lobby took its colour from the selected club (accent with WCAG-checked ink), one motion
  tempo throughout, staggered chip entries and a damped camera push on every hotspot. (`75d8ca8`)
- Real accounts on the game's own Node server, with **per-field conflict-safe progress sync**,
  portable settings, guest play kept intact and a first-login import. (`40b5d26`, `dd6ba87`)

### The public site

- The production build is subpath-safe (`base: './'`), so one `dist/` serves both GitHub Pages
  under `/striker-pro-web/` and the root of `server.ts`. (`2a05978`)
- `DEPLOY.md` documents the re-publish steps, the standalone build and what a static host cannot
  do. (`55d7b02`)

### Forty-eight clubs, graphics pass three, credits

- The roster grew from 15 to 48 clubs across 11 league buckets, from one data module that also
  generates the star trios and crests. (`09729d7`)
- Graphics pass three: fabric detail, bowl shading, wet turf and replay depth of field. (`700800e`)
- A credits screen reachable from the lobby and the pause menu, with a hidden line for Salome —
  a dim star in the footer, or the word typed on the screen. (`62badaa`)

### Smoothness, measured

- A HUD snapshot identical to the previous one no longer re-renders the app; the lobby's idle
  stutter (30 frames over 30 ms in 5 s) went to zero. (`e890772`)
- Scene shaders compile one chunk per frame while the player is still in the lobby, so the first
  camera switch used to stall 95–104 ms and now stalls nothing. (`b939522`)

### Everything fits one window

- Three fit tiers driven by viewport height, the whole lobby on one screen in landscape and
  portrait, paged steps on a phone, the career hub kept on two columns in a portrait window and
  the HUD kept clear of the radar. Measured by a walker that drives every screen at eight
  viewports: 130/130 stops, 0 px overflow, no inner scrollers. (`94c6912..fe6592d`)
- Every touch target is at least 44 px on a coarse pointer, and the wording follows the device:
  "Tap Pass" on a tablet, "Press E" on a keyboard. (`72dabb4`, `f596ebb`)

### Six ways to play 1v1

- Classic, Golden Goal, First to 3, Time Attack, Skills Duel and Attack vs Defence, chosen in
  the lobby, carried by the room and ruled on by the same pure function on both seats and on the
  server. Skills Duel runs through the free-kick challenge it is named after. (`067e76c`, `423a988`)

### The lobby is a place

- The technical area is dressed and alive: tactics board, kit rack, trophy cabinet, ball rack,
  cool boxes, kit bags, a bench with bottles, a lit tunnel mouth, a jumbotron showing your real
  records and next fixture, rippling roof flags, cold-weather steam, jugglers, passing pairs and
  keepers bouncing on their line. Every interactive prop has a name, a ring and a hit area that
  matches what you can see, and each one opens something real. (`6532ff7`, `5fccd14`, `fdc739d`)

### The ball hits what you can see

- Ball-versus-player contact went from one 2.25-unit cylinder around every player to an
  **articulated** set built from the rendered rig: thigh, shin and cleat chains, pelvis, waist,
  a three-capsule chest, head and two arm chains, placed from the joint angles the renderer is
  about to animate. Tested as a sweep along the ball's path so no speed tunnels, with real post
  and crossbar colliders, a net that catches and a rest resolver. A running player's legs are
  where the stride puts them; a diving keeper's body is over the ground he covered. (`2a5a7f9`, `7799f4b`)

### The player-experience fix pass

- An invite link now actually joins the room instead of only pre-filling the code. (`d3720f9`)
- The four blank white slabs in the crowd were corner tifos with no texture; each now carries
  generated club banner art. (`091703c`)
- No HUD panel sits on another: the reward chip, manga callout, event banner and ULTRA target
  were re-laid out and measured at four viewports, and the tactical radar moved out of the dock. (`a3b4ed0`)
- Free-kick readouts became honest: distance converts through the real three-units-per-metre
  pitch scale, heights read in metres, and the panel names the band — direct, long range, or out
  of shooting range. The curl rail starts neutral and gained L/R markers. (`cc500cb`, `54f4c02`)
- The lobby legend is no longer clipped, Match IQ answers wrap in full, and a tablet gets a
  "more below" cue instead of a silently cut panel. (`779e690`)

### 1v1, rebuilt end to end

- A versioned wire protocol with a `hello` handshake, a pure room state machine, snapshot
  interpolation over a 24-frame timeline and guest prediction pulled back onto the authoritative
  line at a capped speed. (`33647de`)
- The server serves validated rooms with ready-up, a 3-second countdown it runs itself, ends
  swapping rematch, and a 20-second reconnect grace window that holds the match clock. (`b14efe6`)
- Real measured ping, jitter and loss in the head-to-head HUD, and a seat that survives a page
  reload through a per-membership token. (`0697a82`)
- A 1v1 lobby flow with a versus intro, plus a full-time card with a mutual rematch and a host
  **End Match** that reaches both seats. Join-by-link accepts a bare code or a pasted URL. (`970ee64`, `112f87e`, `4758972`)

### Touch play and free-kick framing

- Free kicks got a dedicated behind-the-kicker camera, a bent-trajectory preview, a ground shadow
  and a straight aim line. (`8d2ddc7`)
- A touch control layer: a floating stick that appears under your thumb, seven action buttons,
  multi-touch, a one-time hint card and Touch Auto/On/Off. No keyboard event is needed anywhere
  in a touch session — asserted, not assumed. (`f698f64`)

### Robustness

- The pause menu the lobby rework had deleted came back. (`813fcd2`)
- A render throw can no longer white-screen the game: there is an error boundary. (`53677b8`)
- The two taste dials the visuals pass left at their extremes (crowd density, grade contrast)
  were settled. (`ea4edbb`)
- The lobby control strip lists the pause, camera and tactic keys. (`9e02b7a`)

### The visual passes

- A display-space grade pass after `OutputPass` (contrast, saturation, aspect-correct vignette,
  cool-shadow / warm-highlight split tone), a rebalanced colour pipeline, a tighter bloom
  threshold so white kits stop blooming into discs, a brighter key with a tighter shadow frustum
  (7.4 cm texels), real grass and a packed stand. (`f039090`)
- The player draw-call bill was cut and the stands calmed. (`f374b47`)
- The celebration camera is framed for the leaps. (`ac39be9`)
- The lobby responds: hover affordances, camera glides and screen transitions. (`501db8d`)
- Crowd density scales with the quality tier, and the lobby controls have a physical
  affordance. (`aff773e`)

### Bots that read the game

- A shared tactical intent layer (`computeTeamIntent`): the team reads the scoreline, the clock,
  possession and the zone of play, and off-ball players move to match it. (`3f910a1`)

### Free kicks, rebuilt around the shooting you already know

- The free-kick slider panel is gone. A free kick is now click-to-aim on the goal mouth with the
  same power bar as open play, a percentage curl with a neutral start and L/R markers, a dip
  control, lock and lay-off — with a dedicated set-piece camera that shows the bent trajectory.
  (`deac632`)

---

## Known limits

- **Online rooms and cloud accounts need the Node server.** On the static site and in the single
  file, *Create Private Room* and *Join* answer "Unable to reach the match server", and sign-in
  says there is no backend on this host. Device accounts and local storage still work.
- **The ball is intentionally larger than real life** (about twice the real radius). It is a
  readability choice made at the start of the project, and it means literal nutmegs are not
  possible.
- **Free-kick difficulty is the original tuning.** The conversion rate on an aimed free kick
  (roughly one in twelve) was never changed; retuning was offered and not taken.

## Baseline

`e398283` — the AI Studio export the project started from. Nothing before it in this file.
