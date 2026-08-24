# Glass Cadence

A 15s glassmorphism motion-graphics ident built with [HyperFrames](https://github.com/heygen-com/hyperframes) — frosted cards build a branching flowchart under a drifting depth-of-field camera, morph into a dot constellation, burst into editorial content, then curl into an orbiting double-ellipse mark with a serif "Maximize ROI" lockup. Layered SFX throughout.

**Spec:** 1920×1080 · ~15s · layered SFX

| Preview | |
| --- | --- |
| `showcase.mp4` | Final render (also embedded in the gallery this came from) |
| `poster.jpg` | Poster frame |

## Project structure

```
glass-cadence/
├── showcase.mp4          ← final render
├── poster.jpg            ← poster frame
├── info.json             ← gallery metadata
└── edit/                 ← the HyperFrames project
    ├── index.html        ← the composition
    ├── assets/sfx/       ← sound effects
    ├── BRIEF.md          ← creative brief
    └── shot-plan.json    ← shot-by-shot plan
```

## Quick start

1. **Install HyperFrames** if you don't already have it:

   ```bash
   npm install -g hyperframes
   ```

2. **View the timeline** from the project directory:

   ```bash
   cd edit
   npx hyperframes preview
   ```

   This opens the interactive timeline in your browser so you can scrub through the animation.

## Render it yourself

```bash
cd edit
npx hyperframes check                                  # validate first
npx hyperframes render --quality high --output renders/showcase.mp4
```

Renders land in `edit/renders/` (gitignored — regenerate locally).
