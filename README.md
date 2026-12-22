# DRIFTLINE 🏎️🌅

[![make.fun](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/kywi95/makefun-kart-racer-entry/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/kywi95/makefun-kart-racer-entry/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)

Entry for the make.fun bounty [Make the best kart racer game](https://make.fun/bounty/best-kart-racer-game-20261222-1600).

Eight karts, three laps, one small island at sunset — and one rule
nobody else races by: **drifting paints a glowing line behind you,
and crossing your own line while it still glows recharges your
boost.** The braver the drift, the bigger the slingshot.

## How to play

- **WASD / arrow keys** — drive (you start at the back of the grid)
- **Shift** — drift through a bend, release for a boost; drift
  longer to charge a bigger one
- **Space** — use your item: BOOST, BANANA, SHIELD or STAR,
  picked up from the glowing **?** boxes on the racing line
- **M** mute · **R** restart · click or Enter to start

Rivals take their own racing lines, grab items, drop bananas and
spin out on yours. Sand and grass slow you down, the minimap and
live standings keep the pack honest, and the final lap is announced
loudly enough to wake the seagulls.

## Run it

Serve the `game/` folder with any static server and open it in a
desktop browser — fully offline, no build step, no libraries, all
art is canvas paths and all sound is WebAudio synth.

Screenshot scenes (real game state, deterministic): `?shot=cover`,
`?shot=race`, `?shot=drift`, `?shot=win`.

## Layout

- `game/index.html` — the whole game: spline track, physics, AI,
  items, driftline mechanic, HUD, minimap, title and finish screens
- `main.ts` — hand-in: copies `game/` + `screenshots/`, writes
  `dossier.json` via the vendored kit helper
- `screenshots/` — cover, race, drift and finish renders
