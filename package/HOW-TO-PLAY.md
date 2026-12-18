# How to play — Striker Pro 11v11

Everything below is the shipped wording from the game's own control layer, so it matches what
the HUD tells you on the device you happen to be holding.

---

## The two ways to open it

| How | What you get |
|---|---|
| **The site** — <https://flavio-decorny.github.io/striker-pro-web/> | The full game. Everything offline and local works; online rooms and cloud accounts need a server, so those two screens say so plainly. |
| **`striker-pro.html`** — one file, ~2.4 MB | The same game with no server and no internet. Accounts live on that device. This is the one to put on a USB stick or email to a friend. |
| **The source** — `npm install && npm run dev` | Everything, including online rooms, email accounts and progress that syncs. |

---

## Controls

### Keyboard (player one)

| Action | Key |
|---|---|
| Move | `W` `A` `S` `D` or the arrow keys |
| Sprint | hold `Shift` |
| Pass | `E` |
| Lob / through ball | `F` |
| Shoot | `Space` (or click) |
| Skill moves | `R` — tap twice for an Elastico, three times for a Rainbow; `Shift`+`R` for a knock-on; `R`+`Space` for a fake shot |
| Switch player | `Q` |
| Keeper | `G` |
| Pause | `Esc` |
| Camera | `C` |
| Tactic | `T` |

### Keyboard (player two, local play)

Arrows to move, `Enter` pass, `/` lob, `M` shoot, `.` switch. Local four-player 2v2 adds a key
group per seat (`IJKL` and the numpad) alongside pads and touch sticks.

### Touch — iPad, iPhone, any tablet

- **Move:** put your left thumb anywhere on the lower-left grass. The stick base jumps under your
  thumb; the dashed inner circle is the dead zone.
- **Act:** `Shoot`, `Pass`, `Thru` under your right thumb; **hold** `Sprint` and `Skill` to keep
  them engaged.
- **Switch / Keeper:** the two chips above the button cluster.
- **Pause:** the `❚❚` button, top right.
- **Camera:** drag the pitch to orbit, pinch to zoom.
- The first time you kick off you get a one-time **Touch controls** card. Tap **Got it**.
- The `Touch` chip in the lobby bar cycles **AUTO / ON / OFF**; on a narrow screen the sound and
  radar icons hide themselves on purpose.

Nothing in a touch session needs a keyboard — the game asserts that, rather than hoping.

### Gamepad

A standard gamepad drives a seat the same way the keyboard does: stick to move, the two face
buttons for pass and lob, the right trigger and the other face button for shoot and skill.

### Set pieces

| Set piece | Keyboard | Touch |
|---|---|---|
| **Free kick** | Click the goal to aim, click again to lock power. `W`/`S` height, `A`/`D` corner, `Q`/`R` curve, `E` lay-off, `Space` whip shot | Tap or drag on the goal to aim, `◀ ▶` to curl, `Layoff`, `Strike`, `Lock Power` |
| **Penalty** | `W`/`S` height, `A`/`D` corner, `Space` strike | Tap the goal to aim, `Strike` |
| **Throw-in** | Aim, `E` throw, `Space` long | Aim with the stick, `Pass` to throw, `Thru` for a long throw |
| **Goal kick** | Aim the lane, `E` short, `Space` kick | Aim the lane, `Pass` short, `Shoot` to kick long |
| **Corner** | Aim the target, `E` short pass, `F`/`Space` box cross | Tap to aim, `Pass` short, `Thru` to cross |
| **Keeper holds the ball** | `E` throw, `F` lob, `Space` punt | `Pass` to throw, `Thru` long throw, `Shoot` to punt |
| **Aerial ball** | `Space`/`F` to head it, `Space` for a timed volley | `Shoot` to head it, `Shoot` on the bounce for a volley |

A free kick opens a dedicated camera behind the kicker with a bent-trajectory preview and a
range band — **direct** up to 34 m, **long range** 34–46 m, and beyond that the panel says
*out of shooting range* instead of pretending a 103 m punt is a shot. The curl rail starts
**Straight** and is bracketed `◀ L` / `R ▶`.

In shooting the ball, hold the power bar where you want it and lock. Past 60 % you can hit the
jumping **ULTRA SHOT!** target for a bicycle kick.

---

## The screens

### The lobby

You start in the stadium, not in a menu. The camera sits over the technical area and seven props
there are alive: the tactics board, the kit rack, the trophy cabinet, the ball rack, the
jumbotron, the tunnel mouth and the dugout. Each one has a name and a ring; clicking it opens
what it is. The jumbotron shows your real records and your next fixture, and the whole area takes
the colour of the club you picked.

Five camera presets — **Hub**, **Orbit**, **Dugout**, **Penalty**, **Captain** — sit in the bar
with the atmosphere switch: **Night**, **Sunset**, **Rain**.

### Quick Match

Pick two clubs, pick a difficulty (**Amateur 0.8× · Rookie 0.9× · Pro 1× · World Class 1.25× ·
Legend 1.5×**), and kick off. A match is 2:00 with extra time and penalties if it stays level.

### Career Mode

Create your pro — name, number, position — and play the road to world number one across five
tiers. The hub holds your fixtures, your stats and upgrades, transfer offers and the tactics you
take into each match. You can quick-sim a fixture instead of playing it.

### 1v1 / 2P

Three local variants:

- **1v1** on a 3v3 mini-pitch (55 × 36 m), same screen, two minutes plus extra time and penalties.
- **Local co-op** on the full 11v11 stadium, both of you on the same team.
- **Local 2v2**, four humans at once, each seat on its own key group, pad or touch stick.

Plus three activities: **Penalty**, **Free Kick** (a five-round challenge) and **Random Action**.

Online 1v1 is played in six formats, chosen before you kick off and enforced by the room:
**Classic**, **Golden Goal**, **First to 3**, **Time Attack**, **Skills Duel**, **Attack vs
Defence**. The format rules card tells you exactly what wins each one.

### Online

Create a private room and you get a five-character code, a copyable invite link and a
**ready-up** for both seats. The server runs the countdown, swaps ends for the rematch and holds
the match clock for 20 seconds if someone drops — the dropped player can reload and come back to
the same seat. Rooms seat **four** for 2v2. Online 2v2 only starts with all four seats present
and ready.

On the static site or in the single file this screen answers *"Unable to reach the match server"*
and everything else keeps working.

### In the match

The top strip is the clock, the score bug and possession. The radar sits top-right, the chips
above your action buttons are Switch Player and Keeper, and the hint line tells you what the
moment wants — in the words of the device you are using.

Escape (or `❚❚`) opens the pause panel: resume, restart, **End Match**, tactics, weather, sound
and the credits.

A goal brings a celebration picker — twelve of them, from a knee slide to a backflip, a team
huddle and a corner-flag grab — then a replay from a few angles and the score bug catching up.

### Full time

A broadcast summary: both clubs, the score, possession, shots, shots on target and saves, match
number and room, **man of the match**, a highlights reel, and — in an online room — a mutual
rematch that swaps ends.

### Accounts

Sign in with an email and a password. On the Node server your progress is saved per field, so two
sessions cannot clobber each other, and five wrong passwords lock that identity for five minutes.
In the single file you get **device accounts**: email plus password, hashed with PBKDF2 on your
own machine, several profiles per browser, nothing in plaintext and nothing sent anywhere. You can
always play as a guest.

### Tutorial and How to play

The tutorial is nine steps and each one only completes when the engine sees you actually do it.
**How to play** in the lobby is a four-tab reference that fits every iPad size without scrolling.

### Credits

Reachable from the lobby and from the pause menu.

---

## The Salome egg

**Spoiler.** In the credits screen there is a dim `✦` in the footer corner: tap or click it. Or
just type **S-A-L-O-M-E** anywhere on that screen. Either one reveals a line written for one
person; it then stays quiet.

---

## Where the game stops on purpose

- **Online rooms and cloud accounts need the Node server.** There is no way around that in a
  static file, and the game says so in the lobby, the online tab and the sign-in screen.
- **The ball is deliberately about twice life size.** It reads better on a phone; it also means a
  literal nutmeg is not physically possible.
- **Free kicks are the original tuning** — roughly one aimed free kick in twelve goes in. That is
  a difficulty decision that was never changed.
