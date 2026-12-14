# Alpine Drift

A browser-based 3D off-road driving experience set on a winding alpine route. Take an old-school 4×4 and its compact camper trailer through a snow-covered mountain pass, with detailed terrain, winter scenery, responsive vehicle motion and cinematic camera views.

![Alpine Drift gameplay preview](preview.jpg)

## Features

- **Explore a snowy alpine pass** with a winding road, steep elevation changes and winter terrain.
- **Drive a 4×4 with a camper trailer** whose wheels, body motion and hitch respond to steering and movement.
- **Switch camera perspectives** between a chase camera and an in-vehicle hood view.
- **Experience a living environment** with snow-covered firs, rocky slopes, road details, particles and dynamic lighting.
- **Hear a synthesized engine** that reacts to throttle and road speed.
- **Play with keyboard or touch controls** in a modern browser with WebGL 2 support.

## Getting started

### Requirements

- Node.js 22.19 or a compatible newer release
- npm
- A modern browser with WebGL 2 and hardware acceleration enabled

### Install and run

```bash
npm ci
npm run dev
```

Open the local URL printed by Vite (usually `http://localhost:5173`). The first load may take a few seconds while terrain data, textures and shaders are prepared.

### Production build

```bash
npm run build
```

The optimized static site is generated in the `dist/` directory. Deploy the contents of that directory to a static hosting provider.

## Controls

| Input | Action |
| --- | --- |
| `W` or `↑` | Accelerate |
| `S` or `↓` | Brake, then reverse |
| `A` / `D` or `←` / `→` | Steer |
| `C` | Switch camera view |
| `R` | Reset to the starting point |
| `M` | Mute or unmute audio |

Press a driving key to activate the engine audio. Ease off the throttle before tight turns. Touch controls are displayed on touch-oriented devices.

## Technology

- [Three.js](https://threejs.org/) for real-time 3D rendering
- [Vite](https://vite.dev/) for local development and production builds
- JavaScript ES modules for simulation, vehicle systems, scenery, camera and audio
- WebGL 2 for hardware-accelerated graphics

## Project structure

```text
alpine-drift/
├── public/       # Terrain data and environment textures
├── src/          # Game logic, rendering, vehicle, camera and audio modules
├── tools/        # Development, browser and verification utilities
├── docs/         # Reference and attribution notes
├── index.html    # Browser entry point and loading screen
├── package.json  # Scripts and dependencies
└── vite.config.js
```

## Available scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Build the production site |
| `npm test` | Run the browser-based driving checks |
| `npm run check` | Generate a visual world-check report (requires the dev server) |
| `npm run film` | Run the cinematic capture workflow (requires the supported local browser and media tools) |

## Credits and acknowledgements

Alpine Drift is a renamed and adapted version of **Jeep Pass**, originally created by **StarKnightt** and shared with permission. The project has been reorganized and its public-facing name and documentation have been rewritten for this repository. The original creator's work and the applicable third-party notices remain acknowledged; this repository does not claim the original work as newly authored.

The environment textures and terrain data have separate source terms. See [the reference and asset credits](docs/REFERENCE-CREDITS.md) for source details. The MIT notice in `src/LICENSE` applies to the adapted world-taste components identified by the source project; it should not be interpreted as a blanket license for every project asset.

## Notes

This is an experimental browser game. Performance depends on the user's GPU, browser and display resolution. For the best experience, use a desktop browser with hardware acceleration enabled.
