# Striker Pro 11v11 — portal package

This folder **is** the game. `index.html` is at the root, every asset path is relative, and
there is no hostname anywhere in the build: unzip it into any folder, point a web server at
it, and it runs. It also works offline — the single-file `striker-pro.html` beside it needs
no server at all (open it from a USB stick).

```
index.html            the game
assets/               the hashed bundle + stylesheet + favicon
PORTAL.md             this file
striker-pro.html      the same game as one self-contained file
games.html            optional "pick a game" page with an inline player
HOW-TO-PLAY.md        controls, formats, career, HUD legend
README.md, CHANGELOG.md
```

## Hosting

Any static host works — a plain nginx/Apache directory, S3 + CloudFront, Netlify, Vercel,
GitHub Pages, itch.io, Poki, CrazyGames. There is **no build step for the host** and no
server-side dependency: it is HTML, one JS file, one CSS file and an `.ico`.

Two things a host must keep:

- **Serve it over HTTPS.** The game asks for a WebGL2 context; a mixed-content or
  `file://` origin in a frame disables camera/audio gestures in some browsers.
- **Do not rewrite paths.** Everything is relative to `index.html`, including under a
  subdirectory such as `https://example.com/games/striker-pro/`.

MIME types matter only for `.js` (`text/javascript`) and `.woff2` if you self-host fonts;
both are defaults on every mainstream host.

## Embedding

The game is designed to be iframed. Sizing is the embedder's decision: it fills whatever
box it is given, from 320×480 to a 4K window, and re-lays itself out on resize and
rotation without scrolling.

```html
<iframe
  src="/striker-pro/index.html?embed=1"
  title="Striker Pro 11v11"
  allow="fullscreen; autoplay; gamepad; xr-spatial-tracking"
  allowfullscreen
  style="width:100%; aspect-ratio:16/9; border:0; display:block"
></iframe>
```

- `?embed=1` locks the page to the frame (no page scroll, no rubber-band, no page chrome)
  and makes the game post `{ type: 'striker-pro:resize', height }` to the parent on load and
  on every resize, so a page that wants an exact fit can size the iframe from it.
- **`allow="fullscreen"` is required** for the in-game fullscreen button (bottom-left of the
  lobby header and in the match bar, or the `F` key). Without it the browser refuses the
  request and the game says so in a notice instead of silently doing nothing. Escape leaves
  fullscreen, as always.
- **`allow="autoplay"` is what lets the stadium music start by itself.** Without it the
  audio context stays suspended until a gesture; the game then shows a "Tap to turn the
  sound on" pill rather than playing silence.
- `allow="gamepad"` lets a connected controller reach the game (the Gamepad API is blocked
  in a cross-origin frame without it).
- Keyboard input goes to the frame only once it has focus. The game shows "Click the game
  to use the keyboard" whenever it does not, and any click hands it over.
- A match pauses itself when the frame loses focus and resumes when focus comes back, so an
  embedder's page interaction never burns match time.

A responsive suggestion that never overflows the page:

```css
.striker-frame { width: min(100%, 1280px); aspect-ratio: 16 / 9; margin-inline: auto; }
@media (max-aspect-ratio: 4/5) { .striker-frame { aspect-ratio: 9 / 16; } }
```

### Suggested portal metadata

| field | value |
|---|---|
| title | Striker Pro 11v11 |
| description | Arcade 11-a-side 3D football: 62 clubs, tactical AI, free kicks with curl, career mode, 1v1 and four-player local. |
| genre | Sports / Football |
| players | 1 (solo, career) · 2–4 local · 2–4 online with the Node server |
| controls | Keyboard, mouse, touch (on-screen stick and buttons), gamepad |
| orientation | Any. Landscape is the better view; portrait re-fits the whole UI. |
| fullscreen | Yes, in-game button + `F`; Escape exits |
| audio | Procedural stadium audio, no external files |
| size | ~2.4 MB of JS, ~2 MB of that the 3D engine; first play after ~2 s of generated turf and compiled shaders |
| third-party requests | Google Fonts only, with system-font fallback if blocked |
| storage | `localStorage` for settings, career, high scores and (in the single file) device accounts |

## What needs the Node server

Everything above is the static game. Three things are not, and the build says so where a
player would look for them:

- **Online rooms** (1v1, co-op, 2v2 over the network) — they need the WebSocket match server
  in `server.ts`.
- **Cloud accounts and the hosted leaderboard** — they need the same server, plus its
  account database.
- The single-file build gets **device accounts** instead: email + password, PBKDF2-hashed,
  stored in that browser only, several profiles per device. They never leave the machine.

Quick match, career mode, the tutorial, all six 1v1 formats, local two- and four-player
play, free kicks, penalties and every stadium are fully offline.

## Verifying an upload

1. Open the deployed `index.html` directly: the loading screen (wordmark + progress bar)
   should appear within a few hundred milliseconds and hand over to the lobby.
2. Open `games.html`: the game should start inside the inline player, take the keyboard
   after one click, and go fullscreen from the player's own button.
3. Open `embed-test.html` (shipped in the site build and in this zip): it frames the game
   at 320×480, 480×800, 960×540 and 1280×720 at the same time and reports whether each one
   booted, which layout tier it chose and whether a match is running.
