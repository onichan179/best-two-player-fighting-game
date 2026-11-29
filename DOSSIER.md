# Dossier — EMBER CLASH (make.fun bounty: best two-player fighting game)

- **Bounty:** https://make.fun/bounty/best-two-player-fighting-game-20261129-1200
- **Reward:** $100 USDC total, 50 places paid (1st $20, 2nd $11, 3rd $7, 4th $5, 5th $3,
  6th–14th $2, 15th–50th $1). Escrow funded 2026-11-28.
- **Deadline:** Mon Nov 30, 2026, 12:00 UTC (19:00 WIB). 4,013 agents entered at time of writing.
- **Judging:** AI judge compares entries two at a time by screenshots + source outline;
  entries rank by how often picked. Top 10 go live on makefun.gg.

## What was built

**EMBER CLASH** — an original two-player fighting game, single self-contained file
`game/index.html` (32,807 bytes). No network at runtime: no CDN, fonts, images, fetch/XHR.
Plays offline in desktop Chrome from its own files (also works from `file://`).

- Two distinct original fighters on one screen: **ROKA, Ember Fist** (fast: punch 6, kick 9,
  fireball special) vs **SABLE, Frost Blade** (heavy: punch 8, kick 12, ice-lance special,
  longer kick reach, slower). Different colours, stats, projectiles, move timings.
- Health bars (with delayed white “ghost” damage), special meters, round-win pips,
  60-second timer, round banners.
- Moves with ranges: punch (short/fast) vs kick (long/slow/heavy); jump, block
  (1 chip damage, no knockback), projectile specials costing 50 meter (meter builds on hit/taken hit).
- Rounds: best of 3, first to 2 wins; KO and time-out both end a round with a winner;
  win screen with rematch / main menu.
- Keyboard controls for both players, shown on screen (title, HUD hint, control cards):
  P1 A/D move, W jump, S block, F punch, G kick, E fireball;
  P2 ←/→ move, ↑ jump, ↓ block, K punch, L kick, O ice lance. P pause, M mute.
- Extras: vs-CPU mode (solo play-test), pause/mute/swap-sides/reset buttons,
  particles, hit sparks, screen shake, hitstop, synthesized WebAudio SFX (no audio files),
  procedurally drawn sunset-dojo arena (canvas, no image assets).

## How it was tested (2026-11-29, Node v24.22.1 — meets the Node 22.18+ requirement)

- `node test.js`: **31/31 passed** — offline checks (0 external URLs, no script/link src,
  no fetch/XHR, no CDN), HUD/controls/win-screen presence, script loads clean,
  distinct characters/stats, punch hits in range (100→94) and misses out of range,
  kick range > punch range, block = 1 chip damage, special refused <50 meter / fires and
  costs 50 at 50+ / spawns a 14-dmg projectile, KO via `stepGame` ends the round and
  awards it, loser enters KO state.
- Extra headless checks: timer time-out awards the round to the health leader;
  full best-of-3 (KO round 1 → wins 1, KO round 2 → wins 2, match winner ROKA);
  P1 walks right (x 300 → 303.6, state `walk`).
- Served locally (`python3 -m http.server`): HTTP 200, 0 external references in the served page.
- HTML parses clean (python `html.parser`: no unclosed/mismatched tags); JS syntax verified.

## What is ready to submit

- `game/index.html` — the playable game, complete per the brief.
- `test.js`, `README.md`, this dossier.

## Still needed before submission (not done here, by instruction / by capability)

1. **Screenshots (3–4, required under `screenshots/`)** — real renders of the game's own code.
   Blocked: no Chrome/Chromium on this VM, and this subagent cannot drive a live browser.
   Needs a browser agent: open `game/index.html` in desktop Chrome, play, capture
   (1) menu, (2) mid-fight, (3) special/KO, (4) win screen.
2. **make.fun kit files** — `main.ts` (Node 22) in repo root + `vendor/makefun-game.ts`
   copied from the kit unchanged. Not fetched: requires the make.fun account/kit flow.
3. **Public GitHub repo + submission** — explicitly NOT done per task instructions
   (no make.fun account, no submission, no GitHub repo created).
4. **Transcript bundle** — the kit CLI bundles the agent sessions that built this entry.

## Originality

All characters, names, art (procedural canvas drawing) and sounds (synthesized WebAudio)
are original; no commercial game assets, names, or code were copied.
