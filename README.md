# Embervale — The Ashen Crown ✦

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/wangyiyao2800090-boop/embervale-open-world/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/wangyiyao2800090-boop/embervale-open-world/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

Entered on [make.fun](https://make.fun) for the open-world bounty.

An original open-world adventure, built for the make.fun bounty
**best-open-world-game-20261224-0000**.

The shrine flames of Embervale have gone out, the gloom-things hunt by night,
and the Ashen Warden — who loved the vale so much he refused to let it change —
waits on the northern shrine. You are the wanderer who might bring back the dawn.

## The world

One seamless map (5200 × 3800), no loading screens: the village of Emberfall
with its well, lamps and smoking chimneys; the River Ember and its plank bridge;
moonherb meadows; the pinewood with glowing mushrooms; Mirror Lake with reeds
and a fisher; the sunken ruins; snowy peaks; and three shrines — Pines, Tides
and Embers — beneath the Shrine of the Ashen Crown.

- **A living day**: five-minute day/night cycle with dawn and dusk light, stars,
  a moon, fireflies, birdsong by day, lamps and windows lighting up at night.
- **Weather**: clear skies, rolling rain (with generated rain audio) and fog.
- **Six villagers** with names, roles and dialogue — Elder Mira, Bram the smith,
  Sana the herbalist, Pip the shard hunter, Old Odo the fisher, Lute the bard.
  Two run shops (sword sharpening, potions, herb trading).
- **A full quest chain**: gather moonherbs → drive off the gloom → earn the
  Ember Sigil → recover three sun crystals → kindle three shrines (the gloom
  objects) → face the Ashen Warden, who enrages and hurls ash bolts.
- **Combat & growth**: sword arcs, dodge-roll with i-frames, ember bolts,
  stamina and mana, XP and levels, gold and loot drops, potions, death and
  waking by the well.
- **Secrets**: 12 star shards, 6 treasure chests, 11 achievements, and a
  1–3 star dawn rating on the victory screen. Keep exploring afterwards.
- **HUD**: vitals, compass with quest marker and distance, live minimap,
  full map (`M`), quest tracker, satchel (`I`), toasts and banners.
- **Generated audio**: WebAudio chord pads, birds, rain, sword swings, shrine
  chimes — no audio files. **Autosave** to localStorage; rest at the well to heal.
- Touch controls (thumbstick + ATK/E/ROLL) on mobile browsers.

## How to play

- **Move** `WASD`/arrows · **Shift** sprint · **Space** dodge-roll
- **E** talk / gather / open / kindle · **J** or mouse click: sword
- **F** ember bolt (after the Sigil) · **Q** potion
- **M** map · **I** satchel · **H** help · **Esc** pause · **L** save now

Follow the gold marker on the compass and minimap; it always points at your
current quest. Nights are darker and the gloom hunts harder — keep to the lamps.

## Run it

Static files, no build step, no network requests, no external assets — the
whole game (world generation, art, music) is the one file `game/index.html`
(~130 KB of canvas code).

```sh
node serve.ts          # then open http://localhost:8080
# or just open game/index.html in desktop Chrome
```

Screenshot states (used for `screenshots/`, real browser renders):
`?shot=cover`, `?shot=explore`, `?shot=village`, `?shot=night`.

## Handing in

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts   # writes out/dossier.json
```

`main.ts`, `serve.ts`, `LICENSE`, `shots.json` and `vendor/makefun-game.ts` are
the kit scaffolding (main.ts carries an authored header); the game, world,
names, dialogue and sounds are original.
