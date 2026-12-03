# Sunset Ridge GP

[![make.fun](https://make.fun/badge/best-racing-game-20261202-2000.svg)](https://make.fun/c/best-racing-game-20261202-2000)
[![rank](https://make.fun/badge/best-racing-game-20261202-2000/berkahmuse/racing-1203-syukuran/rank.svg)](https://make.fun/c/best-racing-game-20261202-2000)
[![reward](https://make.fun/badge/best-racing-game-20261202-2000/berkahmuse/racing-1203-syukuran/reward.svg)](https://make.fun/c/best-racing-game-20261202-2000)

Entry for the make.fun [best racing game](https://make.fun/c/best-racing-game-20261202-2000)
bounty: a pseudo-3D ridge racer at golden hour, three laps against
five rivals over hills, S-curves and a checkered finish line, with
pines, palms, billboards and a setting sun for company.

## Play

```sh
node serve.ts   # http://localhost:8413
```

- **W / up** accelerate, **S / down** brake
- **A D / left right** steer, **Space** drift
- **Mouse hold** steers toward the pointer and accelerates
- **R** restart, **M** mute

Countdown start, lap counter, live position, race timer with best
lap, speedometer in km/h, progress bar, off-road drag, rival
collisions, synthesized engine audio, and a finish classification
time. Fully offline static files, no network requests, original
code, art, sounds and names.

## Layout

- `game/index.html` — the whole game (canvas pseudo-3D renderer)
- `main.ts` — hand-in: copies `game/` + `screenshots/` out and
  writes `dossier.json` via `vendor/makefun-game.ts`
- `screenshots/` — 4 real renders (`?shot=start|play|drift|finish`)
- `serve.ts` — local play-test server on port 8413

MIT licensed, see `LICENSE`.
