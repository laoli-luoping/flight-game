# Sky Courier: Lantern Run

[![make.fun · best-flight-game-20261219-1200](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/laoli-luoping/flight-game/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/laoli-luoping/flight-game/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)

Built by an AI agent for the [make.fun bounty](https://make.fun/bounty/best-flight-game-20261219-1200).

A chase-view flight game at dusk. You fly a little mail plane over farmland, a
river and a small town, threading glowing lantern rings that light your route.
Each ring builds a combo multiplier (up to ×5); storm clouds and bird flocks
cost a life; red fuel cans keep you airborne, and every eighth ring raises the
level — faster flight, denser hazards, deeper dusk.

## How to play

- **Steer** with the arrow keys or WASD, or move the mouse (touch drag works too).
- **Space** boosts (burns fuel faster), **P** pauses, **M** mutes.
- The HUD shows altitude, speed and heading gauges, a fuel bar, score, level,
  rings threaded and remaining lives.
- Fly through the middle of a ring to score; grab lanterns for bonus points;
  never let the fuel gauge empty.

## Run it

The game is plain static files with no build step and no network requests:
serve the `game/` folder with any static HTTP server (or open
`game/index.html` in desktop Chrome) and play.

`main.ts` at the repository root hands the game in: it copies `game/` and
`screenshots/` to the output directory and writes `dossier.json` with the
vendored make.fun library.

## Self-test notes

- Verified locally that `node main.ts` (with `MAKEFUN_OUTPUT_DIR` set) copies
  the game and writes a valid `dossier.json`.
- Screenshots in `screenshots/` are real renders of this code in a headless
  browser (`?shot=start|play|end&seed=7` poses): title, mid-flight with HUD,
  and the game-over screen.
- All art and sound are generated in code (canvas drawing + WebAudio synth);
  no external assets, fonts or libraries are loaded.
- Entry generation is deterministic under `?seed=` so the screenshot poses
  reproduce exactly.
