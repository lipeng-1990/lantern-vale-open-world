# Lantern Vale — A Tiny Open World

An original open-world HTML5 game in a single file (`game/index.html`):
Canvas 2D rendering and WebAudio-synthesized sound, zero assets, zero network
requests, zero third-party libraries. It plays offline in a desktop browser
from its own files, and also supports touch.

The vale lanterns have gone dark. You are the red-scarfed wanderer of
**Lantern Vale**: take the quest from Elder Marigold in Ember Village, ride
your horse Biscuit along the winding road, gather the **5 Sun Shards**
(Frostpeak, Whisperwood, Mirror Lake, the east cliffs, Amber Dunes), light
the **3 vale lanterns**, and raise the beacon at the Sun Shrine — before the
third night falls.

## The world

One continuous, freely traversable map (3400×2500) with named landmarks and a
dashed road route you can follow on foot or on horseback:

- 🏡 **Ember Village** — houses with smoking chimneys, a turning windmill, NPCs
- 🌲 **Whisperwood** — pine and oak forest, slimes, berry bushes
- 🏔 **Frostpeak** — snowfields, peaks and prowling wolves
- 🌊 **Mirror Lake** — a plank bridge, a striped lighthouse with a night beam
- 🏜 **Amber Dunes** — desert, cacti, an oasis and a trader
- ⛩ **Sun Shrine** — torii gate, floating beacon crystal

A full day/night cycle (sun, moon, stars, lit windows, lantern glow), passing
clouds and occasional rain. A minimap shows the whole vale, the road route,
landmarks, shards, lanterns and a pulsing quest marker.

## How to play

Open `game/index.html` in a desktop browser, or run `node serve.ts` and visit
http://localhost:8080.

- **WASD / arrow keys** — move (touch: left-thumb joystick)
- **Shift** — run
- **Space / click** — swing your sword (chop trees, mine rocks, fight foes)
- **E** — talk to NPCs, ride/dismount Biscuit, gather berries, light lanterns
- **Q** — eat a berry (+3 HP) · **R** — restart · **M** — mute

Systems: quest chain with golden objective marker and dialog, inventory
(berries / wood / stone / Sun Shards), XP and levels (+max HP), hearts with
daytime regeneration, slime and wolf AI (wolves hit harder, foes aggro
further at night), gathering with regrowth, respawning foes, win screen with
stats, lose screen if day 4 dawns with the lanterns still dark, and free-roam
after victory.

## Layout

- `game/index.html` — the whole game
- `main.ts` — Node entry that copies `game/` + `screenshots/` to the output
  directory and writes `dossier.json` (make.fun kit flow)
- `vendor/makefun-game.ts` — make.fun kit file, copied unchanged
- `screenshots/` — real renders of the game (title, village quest, lake
  bridge, night shrine)
- `shots.json` — screenshot staging queries (`?shot=title|village|wild|night`)
- `serve.ts` — tiny static server for local play

## License

MIT — see `LICENSE`.

[![make.fun](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)
