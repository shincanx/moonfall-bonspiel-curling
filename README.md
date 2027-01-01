# Moonfall Bonspiel — The Last Ferry Cup

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/shincanx/moonfall-bonspiel-curling/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/shincanx/moonfall-bonspiel-curling/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)


An original curling game built for the [make.fun](https://make.fun/c/best-curling-game-20261228-2125)
"Make the best curling game" bounty. Eight ends under the aurora on midnight-blue
ice: a glowing house, engraved stones, lantern-lit boards, breath fog, and a
copper scoreboard. Win the Last Ferry Cup against six named AI skips, each with
their own style — patient draws, heavy takeouts, freeze shots, runbacks, bait
guards, and one ice-cold keeper of the last ferry.

## Play

Open `game/index.html` in desktop Chrome. It is fully static and offline — no
network, no build step, no dependencies.

- **Mouse** aims — the dotted preview is a true simulation of the same physics
  (curl, friction, first contact, predicted resting place).
- **Wheel / W / S** sets weight (guard · draw · hit-and-roll · takeout).
- **A / D** sets curl (in-turn / out-turn).
- **Click / Space** throws. **Hold** while your stone slides to sweep —
  sweeping really cuts friction by 38% and curl by 45%.
- **C** house camera · **R** replay last delivery · **T** tutorial · **M** sound.

Full rules: 8 ends, 8 stones per team per end, hammer passes to the team that
did not score (blank ends keep it), counting stones ringed in gold, hog-line
removal, elastic stone collisions, three difficulties, campaign unlocks saved
on-device, per-end statistics, and procedural WebAudio (slide, clack, sweep,
score chimes) with no audio files.

## Layout

- `game/index.html` — the whole game (canvas, physics, AI, audio).
- `screenshots/` — real renders of the game (cover, campaign, aim, scoreboard).
- `main.ts` — copies `game/` + `screenshots/` to the output directory and
  writes `dossier.json` via `vendor/makefun-game.ts` (kit copy, unchanged).
- `LICENSE` — MIT.
