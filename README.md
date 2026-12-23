# Nusantara Nitro — Kart Racer

[![make.fun · best-kart-racer-game-20261222-1600](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/ysarmyy10/nusantara-kart-racer/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/ysarmyy10/nusantara-kart-racer/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)

A single-file, offline, desktop kart racer built for the Make.fun
[best-kart-racer-game-20261222-1600 bounty](https://make.fun/bounty/best-kart-racer-game-20261222-1600).
No paid or external assets, no network requests: everything (track, karts,
trees, HUD) is drawn on a canvas at runtime.

![Track](screenshots/track.png)
![Starting grid](screenshots/grid.png)
![Boost item pad](screenshots/item.png)
![Lap 2](screenshots/lap.png)

## Play

Option A — just open the game file in a desktop browser:

```
game/index.html
```

Option B — serve it locally (Node 22, no dependencies):

```
node serve.ts
# open http://localhost:8080/
```

## Controls

| Key | Action |
|---|---|
| W / ↑ | Accelerate |
| S / ↓ | Brake / reverse |
| A, D / ←, → | Steer |
| Shift | Boost (uses the boost meter) |
| Space | Drift (refills boost) |
| P / Esc | Pause |
| R | Restart |
| Enter / click | Start / race again |

## Race format

- 8 racers (you + 7 AI), 3 laps, 8 checkpoints per lap.
- Live position, lap counter, race timer, speedometer, boost meter, minimap.
- Cyan boost pads refill boost; drifting also refills it.
- Off-track grass slows you down; kart-to-kart contact bumps and slows you.
- Wrong-way warning, countdown start, pause, and a finish standings screen
  with your total time and best lap.

## Structure

```
main.ts            entrypoint: builds the dossier (no dependencies)
serve.ts           local static server for game/
game/index.html    the whole game, offline, no network assets
vendor/makefun-game.ts  official kit file, unmodified
screenshots/       real render screenshots (track, grid, item, lap)
LICENSE            MIT
```

## License

MIT — see `LICENSE`.
