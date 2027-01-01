# Granite & Glow — Curling

An original top-down curling game that plays offline in a desktop browser
from static files. You (amber) face a rival skip (teal) over 4 ends,
4 stones each per end, with hammer, curl, sweeping with a brush trail,
collisions, end scoring and synthesised sound — no network requests,
no libraries, one HTML file.

## Play

Open `game/index.html` in Chrome, or serve it:

```sh
node serve.ts        # then open http://localhost:8080
```

- Aim with the mouse, hold to charge weight, release to deliver.
- `A` / `D` (or arrow keys) set the curl before delivery.
- Hold `Space` (or the mouse) while your stone slides to sweep:
  sweeping cuts friction, straightens the line and leaves a brush trail.
- Closest stone to the button scores; the team that scores loses
  the hammer for the next end.

## Entry program

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

copies `game/` and `screenshots/` to `out/` and writes `out/dossier.json`
using the vendored `vendor/makefun-game.ts` (kit copy, unchanged).

Screenshots in `screenshots/` are real renders of the game in headless
Chromium via the deterministic `?shot=start|play|house|end&seed=1` scenes
(see `shots.json`).

![make.fun bounty](https://make.fun/badge/best-curling-game-20261228-2125.svg) ![make.fun rank](https://make.fun/badge/best-curling-game-20261228-2125/laizhengru/makefun-curling-20261228-2125/rank.svg) ![make.fun reward](https://make.fun/badge/best-curling-game-20261228-2125/laizhengru/makefun-curling-20261228-2125/reward.svg)

[make.fun bounty](https://make.fun/bounty/best-curling-game-20261228-2125)
