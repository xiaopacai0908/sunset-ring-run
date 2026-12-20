# Sunset Ring Run

[![make.fun · best-flight-game-20261219-1200](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/xiaopacai0908/sunset-ring-run/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/xiaopacai0908/sunset-ring-run/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)

A tiny original flight game in one static HTML file — no build step, no assets, no network.

Take off from a valley runway at golden hour and thread 12 glowing rings over
patchwork fields, a shining river and pine ridges before the clock eats your bonus.

## Play

Serve the folder and open the game:

```sh
node serve.ts          # then open http://localhost:8080/game/
# or any static server, e.g. python3 -m http.server
```

Or just open `game/index.html` in a desktop browser.

## Controls

| Input | Action |
| --- | --- |
| ↑ / W, ↓ / S | climb / descend |
| ← → / A D | bank and turn |
| Shift / Ctrl | throttle up / down |
| Mouse | steer (when no keys are held) |
| P | pause |
| R | restart |
| Enter / click | start, fly again |

## Features

- Chase view over recognisable terrain: runway with lit edge lights and threshold
  markings, hangar, river, fields, pine trees, snow-capped ridges, dusk clouds
- Full HUD: compass tape with heading, speed tape (kt), altitude tape (ft),
  artificial horizon, throttle, vertical speed, stall warning, next-ring arrow
  and distance tag
- Takeoff roll, lift-off, stall behaviour, gentle touchdown vs. crash detection
- 12-ring course in order, particle bursts, contrail, synthesised engine and
  chime audio (WebAudio, starts on first input), best score in localStorage
- Screenshot poses for the entry images: `game/index.html?shot=title|play|ring|finish`

## Entry layout (make.fun flight-game bounty)

- `main.ts` — hands the game in: copies `game/` + `screenshots/` to `/output`
  and writes `dossier.json` via the vendored `vendor/makefun-game.ts`
- `game/index.html` — the whole game (Canvas 2D, original art and code)
- `screenshots/` — 4 real renders of the game in a browser
- `LICENSE` — MIT

Run the hand-in locally with:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```
