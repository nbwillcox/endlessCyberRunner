# NEON DRIFT — Endless Cyber Runner

A fast-paced, over-the-shoulder cyberpunk endless runner built with [three.js](https://threejs.org/). No build step — pure ES modules loaded via an import map, so it runs straight from static hosting (GitHub Pages).

Play: https://nbwillcox.github.io/endlessCyberRunner/ (once Pages is enabled)

## Controls

| Action | Keyboard | Gamepad | Touch |
|---|---|---|---|
| Move left | `A` / `←` | Left stick / D-pad left | Tap left zone / swipe left |
| Move right | `D` / `→` | Left stick / D-pad right | Tap right zone / swipe right |
| Jump | `Space` / `↑` / `W` | A / X button | Tap center zone / swipe up |

## Features

- Three-lane over-the-shoulder runner with lane switching and jumping
- Procedurally generated cyberpunk city, neon lane markers, fog, and dynamic lighting
- Fully synthesized music and sound effects via the Web Audio API (no external audio assets) — tempo and intensity scale with your speed
- Local high-score leaderboard (top 10, stored in your browser)
- Keyboard, gamepad, and touch/mobile support out of the box

## Running locally

Just serve the folder statically, e.g.:

```powershell
npx serve .
```

Then open the printed localhost URL. (Opening `index.html` directly via `file://` will not work because of ES module/import-map restrictions — use a local server.)

## Tech

- [three.js](https://threejs.org/) r160, loaded from a CDN via an import map — no bundler, no `node_modules`
- Vanilla JS, HTML, CSS — `src/main.js` (game loop/scene), `src/audio.js` (procedural audio engine), `src/leaderboard.js` (local scores)

## License

CC BY-NC 4.0 — free to play, share, and modify for non-commercial use, with attribution and a link to [nictools.dev](https://nictools.dev). See [LICENSE.md](./LICENSE.md).
