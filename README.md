# House & Hammer — Curling

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/zhangfu172-bit/house-and-hammer-curling/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/zhangfu172-bit/house-and-hammer-curling/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

Entered in [Make the best curling game](https://make.fun/bounty/best-curling-game-20261228-2125) on make.fun.

A complete curling match in a single HTML file. **You (red) against the AI
skip (yellow)**: 4 ends, 6 stones each per end, the hammer to whoever did not
score last, and only the team with the stone closest to the button scores —
one point for every stone beating the opponent's best.

![The sheet, aim line and house](screenshots/1-sheet.jpg)
![House close-up: red is shot stone](screenshots/2-house.jpg)
![Sweeping a stone down the sheet](screenshots/3-sweep.jpg)
![Match won 6–4](screenshots/4-win.jpg)

## How to play

Open `game/index.html` in any desktop browser — that's it. No build step, no
network, no external assets; every pixel is drawn on a canvas and every sound
(slide, stone clack, score chime) is synthesized with WebAudio.

Or serve it with the included Node 22 entry point:

```sh
node serve.ts           # static server on http://localhost:8080/
MAKEFUN_OUTPUT_DIR=out node main.ts   # hand in: copy game/ + screenshots/, write dossier.json
```

## Controls

| Input | Action |
|---|---|
| Mouse | Aim (dotted line predicts the curling path and resting spot) |
| `A` / `D` | Set spin — curl left / curl right |
| Hold mouse or `Space`, release | Charge power, release to throw |
| Hold mouse or `S` while sliding | **Sweep!** Less friction, less curl — the stone runs farther and straighter |
| `←` / `→` | Fine aim |
| `C` | Camera: follow stone / whole sheet / house close-up |
| `V` | Sound on/off |
| `Enter` / click | Next end |
| `N` | New match |

## The curling in it

- **Draws, guards and takeouts**: the AI skip reads the house and picks a shot.
- **Curl**: spin bends the stone sideways, more as it slows — aim off the broom.
- **Sweeping**: hold to sweep your own stone; broom trails mark the melted pebble.
- **Hog-line rule**: a stone stopping short of the hog line is removed.
- **Hammer**: last stone of the end goes to the team that did not score; blank
  ends keep the hammer where it is.
- Stone-on-stone physics with near-elastic collisions — raise, freeze, or blast
  the shot stone out of the house.

## Screenshots

The four screenshots are staged scenes (`?scene=overview|house|sweep|score`).
This build machine has no headless browser, so they were produced by recording
the game's own Canvas draw calls and rasterising them with Pillow — the game's
drawing code, not a browser-native capture. Open `game/index.html?scene=house`
in a browser to see the same frame rendered live.

## Verification

`test/simulate.mjs` (kept beside the entry) runs the game's own script with DOM
stubs: draw weight reaches the house, spin curls both ways, a takeout moves the
target, the hog rule removes short stones, scoring counts only stones beating
the opponent's best, blank ends score nothing, and a full 4-end / 48-stone
match against the AI completes. 8/8 checks pass.
