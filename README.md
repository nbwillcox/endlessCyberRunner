# NEON DRIFT — Endless Cyber Runner

A fast-paced, behind-the-runner cyberpunk endless runner built with [three.js](https://threejs.org/). No build step — plain ES modules loaded through an import map, so it runs straight from static hosting (GitHub Pages).

Play: https://nbwillcox.github.io/endlessCyberRunner/ (once Pages is enabled)

## Controls

| Action | Keyboard | Gamepad | Touch |
|---|---|---|---|
| Move left | `A` / `←` | Left stick / D-pad left | Tap left zone / swipe left |
| Move right | `D` / `→` | Left stick / D-pad right | Tap right zone / swipe right |
| Jump | `Space` / `↑` | A | Tap upper center / swipe up |
| Slide | `S` / `↓` | B / D-pad down | Tap lower center / swipe down |
| Pause | `Esc` / `P` | Start | Pause button |
| Start / retry | `Enter` / `Space` | A / Start | Tap the button |

The first key of each action can be rebound under **Controls**. The pause menu also has **Settings** (music and effects volume, graphics tier, motion blur, screen shake) and **Back to Arcade**. The game pauses itself when the window loses focus.

Low obstacles (dumpsters, trash, barriers, robo-dogs, cats) can be jumped. Overhead ones (delivery drones, clearance booms) have to be slid under. Tall ones (vending machines, noodle carts, arrow boards, pedestrians) have to be dodged.

## Things to chase

- **Shards** — 10 points each.
- **Power-ups** — magnet (pulls shards in for 8 s), shield (absorbs one crash), x2 (double score for 10 s).
- **Combos** — every obstacle you go over or under adds to a streak worth up to 100 points a clear.
- **Sectors** — every 600 m the city changes district (Neon Core, Jade Market, Ember Row, Ultraviolet) with a 250 point bonus.

## Rendering

- Physically based pipeline: HDR render targets, ACES filmic tone mapping, image-based lighting from a baked neon environment, physical light units
- Motion-captured, skinned runner with a real run cycle; skinned android pedestrians
- Wet-asphalt road shader: planar mirror reflections blurred by roughness, puddles that grow as it rains, rain ripples, worn lane paint and LED road studs
- Pooled street lamps and neon spill lights that travel with the runner, plus a shadow-casting key light
- Procedural city: tiling facades with lit windows, shopfronts, blade signs, billboards, gantries, skybridges, lantern strings, cables, flying traffic, steam vents
- Weather: instanced rain streaks that lean with your speed, rising wetness, lightning and thunder
- Post-processing: HDR bloom, speed blur at the frame edges, chromatic fringing, vignette, film grain
- Every texture is generated in code at startup — there are no image files

### Quality tiers

The **GFX** button on the title screen cycles `AUTO → HIGH → MEDIUM → LOW` (saved in the browser). `AUTO` picks from the GPU: discrete cards get `HIGH`, integrated graphics `MEDIUM`, phones and software renderers `LOW`. On top of that the game lowers its internal resolution by itself if the frame rate drops.

| Tier | Mirror reflections | Shadows | MSAA | Lights |
|---|---|---|---|---|
| High | 1024px | 2048px | 4x | 6 lamps + 3 neon |
| Medium | 512px | 1024px | off | 4 lamps + 2 neon |
| Low | off (environment map only) | off | off | 3 lamps + 1 neon |

## Audio

Music and every sound effect are synthesized with the Web Audio API — tempo follows your speed, and rain, thunder and footsteps follow the weather.

## Running locally

Serve the folder statically:

```powershell
npx serve .
```

Then open the printed localhost URL. Opening `index.html` through `file://` will not work (ES modules and import maps need a server).

## Layout

```
index.html            page, HUD, menus
src/main.js           game loop, input, pacing, camera
src/environment.js    sky, lighting, wet road shader + mirror pass, city
src/textures.js       all procedural textures
src/runner.js         character loading and animation
src/obstacles.js      obstacle models and pools
src/weather.js        rain, wetness, lightning
src/postfx.js         bloom and lens pass
src/audio.js          synthesized music and effects
src/config.js         quality tiers
src/settings.js       volumes, toggles and key bindings
src/leaderboard.js    local top 10
src/character.js      procedural stand-in runner if the models cannot be fetched
```

## Third-party assets

- [three.js](https://threejs.org/) r160 (MIT), loaded from unpkg.
- The runner (`Soldier.glb`) and pedestrian (`Xbot.glb`) models and their animations are the sample characters from the [three.js examples](https://github.com/mrdoob/three.js/tree/r160/examples/models/gltf), originally from [Mixamo](https://www.mixamo.com/). They are fetched at runtime from the three.js repository via jsDelivr, are **not** stored in this repository, and are **not** covered by this project's license — they remain under their own terms.

## License

CC BY-NC 4.0 for this project's own code and generated art — free to play, share, and modify for non-commercial use, with attribution and a link to [nictools.dev](https://nictools.dev). See [LICENSE.md](./LICENSE.md).
