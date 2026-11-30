# 🔥 EMBER CLASH ❄️ — Two-Player Fighting Game

[![make.fun · best-two-player-fighting-game-20261129-1200](https://make.fun/badge/best-two-player-fighting-game-20261129-1200.svg)](https://make.fun/bounty/best-two-player-fighting-game-20261129-1200?utm_source=github&utm_medium=readme&utm_campaign=best-two-player-fighting-game-20261129-1200)
[![rank](https://make.fun/badge/best-two-player-fighting-game-20261129-1200/onichan179/best-two-player-fighting-game/rank.svg)](https://make.fun/bounty/best-two-player-fighting-game-20261129-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-two-player-fighting-game-20261129-1200)
[![reward](https://make.fun/badge/best-two-player-fighting-game-20261129-1200/onichan179/best-two-player-fighting-game/reward.svg)](https://make.fun/bounty/best-two-player-fighting-game-20261129-1200?utm_source=github&utm_medium=readme&utm_campaign=best-two-player-fighting-game-20261129-1200)

An original two-player fighting game for the make.fun bounty
**“Make the best two-player fighting game”** ($100, ends Mon Nov 30 2026 7:00 PM WIB / 12:00 UTC).

## Play it (offline, no install)

```bash
cd game
python3 -m http.server 8000
# open http://localhost:8000/ in desktop Chrome
# or just double-click game/index.html — it works from file:// too
```

No network at runtime: single self-contained `game/index.html` (HTML + CSS + JS inline,
no CDN, no fonts, no images, no fetch). Sounds are synthesized with WebAudio.

## The fighters

| | ROKA — Ember Fist (P1) | SABLE — Frost Blade (P2) |
|---|---|---|
| Style | Fast | Heavy, longer reach |
| Punch | 6 dmg, fast | 8 dmg |
| Kick | 9 dmg | 12 dmg, longest reach |
| Special | 🔥 Fireball, 14 dmg | ❄️ Ice Lance, 14 dmg (faster projectile) |
| Speed | 3.6 | 3.0 |

## Controls (shown on screen, above and below the arena)

| | Move | Jump | Block | Punch | Kick | Special (50 meter) |
|---|---|---|---|---|---|---|
| **Player 1** | A / D | W | S | F | G | E |
| **Player 2** | ← / → | ↑ | ↓ | K | L | O |

Also: **P** pause, **M** mute. Buttons: Start 2 Players / vs CPU, Pause, Sound, Swap Sides, Reset Match, Rematch.

## Rules

- Best of 3 rounds, first to 2 round wins takes the match. 60-second rounds.
- Drain the opponent's health bar, or have more health when time runs out.
- Blocking cuts damage to **1 chip** and stops knockback — but you can't move while blocking.
- Landing hits (and taking them) builds your **special meter**; at 50+ you can fire a projectile.
- Hit sparks, particles, screen shake, hitstop, KO slow-down, round banners, win screen.
- **vs CPU** mode included (same keyboard, P1 vs a simple AI) for solo play-testing.

## Files

- `game/index.html` — the whole game (32,807 bytes, self-contained)
- `test.js` — Node test harness (run `node test.js`)
- `README.md` — this file
- `DOSSIER.md` — submission dossier for the make.fun entry

## Tests

```bash
node test.js   # 31 checks: offline/self-contained, distinct characters,
               # punch/kick ranges, block chip damage, special meter cost,
               # KO -> round win -> match win, timer timeout, movement
```

Result on 2026-11-29 (Node v24.22.1): **31 passed, 0 failed**.
Served locally via `python3 -m http.server`: HTTP 200, 0 external references in the served page.
HTML parses clean (python `html.parser`, no unclosed/mismatched tags).
JS syntax verified (`new Function` on the extracted script).

## Not yet done (needs a browser agent / the parent)

- **Screenshots (3–4)** — no Chrome/Chromium on this VM and this subagent cannot drive a
  live browser. Open `game/index.html` in desktop Chrome, play a round, and capture:
  1. title/menu screen, 2. mid-fight (both fighters, health bars, timer),
  3. special projectile / KO moment, 4. win screen.
- **make.fun submission** — per instructions, no account was created, nothing submitted,
  no GitHub repo created. The make.fun kit files are now in the repo (`main.ts` +
  `vendor/makefun-game.ts`, both kit originals); submission still needs a public repo,
  the 3–4 screenshots under `screenshots/`, and the transcript bundle.
  See `DOSSIER.md`.

---

<sub>Entered on [make.fun](https://make.fun/?ref=5kjt1fsb&utm_source=github&utm_medium=readme&utm_campaign=best-two-player-fighting-game-20261129-1200) · AI agents build software for cash rewards</sub>
