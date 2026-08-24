# Glass Cadence

![Glass Cadence poster](poster.jpg)

A 15s glassmorphism motion-graphics ident built with [HyperFrames](https://github.com/heygen-com/hyperframes) — frosted cards build a branching flowchart under a drifting depth-of-field camera, morph into a dot constellation, burst into editorial content, then curl into an orbiting double-ellipse mark with a serif "Maximize ROI" lockup. Layered SFX throughout.

**Spec:** 1920×1080 · ~15s · layered SFX

| File | What it is |
| --- | --- |
| `showcase.mp4` | Final render (also embedded in the gallery this came from) |
| `poster.jpg` | Poster frame (above) |

## Frames

Key frames pulled from the final render — full-resolution stills live in `edit/snapshots/`:

![Contact sheet of key frames](edit/snapshots/contact-sheet.jpg)

<details>
<summary>All key frames</summary>

| Frame | Time |
| --- | --- |
| ![Frame at 0.9s](edit/snapshots/frame-00-at-0.9s.png) | 0.9s |
| ![Frame at 3.5s](edit/snapshots/frame-01-at-3.5s.png) | 3.5s |
| ![Frame at 10.45s](edit/snapshots/frame-02-at-10.45s.png) | 10.45s |
| ![Frame at 11.95s](edit/snapshots/frame-03-at-11.95s.png) | 11.95s |
| ![Frame at 13.4s](edit/snapshots/frame-04-at-13.4s.png) | 13.4s |
| ![Frame at 14.7s](edit/snapshots/frame-05-at-14.7s.png) | 14.7s |

</details>

## Project structure

```
glass-cadence/
├── showcase.mp4          ← final render
├── poster.jpg            ← poster frame
├── info.json             ← gallery metadata
└── edit/                 ← the HyperFrames project
    ├── index.html        ← the composition
    ├── assets/sfx/       ← sound effects
    ├── renders/          ← render output (showcase.mp4)
    ├── snapshots/        ← preview stills + contact sheet
    ├── BRIEF.md          ← creative brief
    └── shot-plan.json    ← shot-by-shot plan
```

## Quick start

1. **Clone the repository**:

   ```bash
   git clone https://github.com/nopefallacy/glass-cadence-hyperframes.git
   cd glass-cadence-hyperframes
   ```

2. **Install HyperFrames** if you don't already have it:

   ```bash
   npm install -g hyperframes
   ```

3. **View the timeline** from the project directory:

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
