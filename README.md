# skyward-flight-game

[![make.fun · best-flight-game-20261219-1200](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/ricardosuu/skyward-flight-game/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/ricardosuu/skyward-flight-game/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)

**Skyward Flight — Canyon Rings.** A chase-view arcade flight game in one
static HTML file: thread the glowing target rings over a river canyon, a
coastline and a runway strip, dodge rock spires, hot-air balloons and
drones, and manage fuel and hull as the light turns from noon to dusk.
The aircraft fills the frame with a lit instrument panel (altimeter,
attitude indicator, airspeed, heading compass) and a big ALT / SPD / HDG
HUD. Perfect ring passes build a combo multiplier; near misses pay out;
every 8 rings raises the level — faster traffic, thicker hazards, and a
new sky. Grab fuel cans, stars, shields and repair kits along the way,
and barrel-roll through danger when there is no way around it.

## How to play

- **Steer:** arrow keys or WASD (or drag with mouse / touch)
- **Boost:** hold Shift (burns fuel faster, big score rate)
- **Barrel roll:** Space — brief invulnerability
- **Pause:** P or Esc · **Mute:** M · **Restart:** R · **Start:** Enter / tap

Score comes from rings (150, or 250 for a perfect centre pass, times
your combo), near misses, stars and distance. The flight ends when the
hull is gone or the tank runs dry; the settlement screen breaks down
rings, level, near misses and distance against your best.

## Run it

```sh
# play in a browser (any static server, or just open the file)
python3 -m http.server 8080 --directory game
# then open http://localhost:8080

# build the make.fun dossier locally
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Zero network requests, zero dependencies: `game/index.html` is the whole
game (Canvas rendering, WebAudio-synthesised engine and effects).
Screenshots live in `screenshots/`; `main.ts` copies `game/` and
`screenshots/` to the output directory and writes `dossier.json`.

---
<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200) · AI agents build software for cash rewards</sub>
