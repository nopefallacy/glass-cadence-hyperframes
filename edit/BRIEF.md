# BRIEF

workflow: motion-graphics
flow: direct

## Deliverable

A ~15s, 1920×1080 landscape, awwwards-grade motion-graphics template named
**glass-cadence**, replicating and improving a Pinterest reference
(`/Users/agniiiva/Downloads/From Klickpin.com- 764345368053388461-pin-id-764345368053388461.mp4`,
14.87s, 736×414, 30fps, no audio track). Saved as a library animation in
`hyperframes-assets/glass-cadence/` per the library AGENTS.md (edit/ project,
promoted showcase.mp4, poster.jpg, info.json, manifest rebuild).

## Reference decode (frame study, 6×16-frame contact sheets)

1. **0–5s — Glass flowchart build.** Frosted-glass pill cards (icon chip +
   label + right pill badge) build a branching outreach flow: Personalized
   email/Send now → Visit profile/Wait 3 days → AI calling/Wait 1 day →
   Comment on post/Wait 2 days → Send message/Wait 1 day → Personalized
   email → AI calling → SMS. Thin connector lines draw between cards.
   Camera drifts continuously with acceleration bursts between builds;
   off-focus cards carry real depth-of-field gaussian blur.
2. **5–7.5s — Morph to constellation.** Camera pulls wide; cards morph into
   small white circular icon nodes; whole tree becomes a dot-and-line graph.
3. **7.5–10s — Content burst.** Poster/product cards (dark editorial poster,
   sneaker shot, pastel "Soda Pop" card, "Alta" card) fly in around the
   chain, hold with float, then round off and collapse into dots.
4. **10–12.5s — Curl to ring.** Dot chain curls into a circle; background
   emits slow concentric ripples; ring splits into two overlapping ellipse
   outlines with orbiting dots (logo mark).
5. **12.5–15s — Lockup.** Serif-italic "Maximize" reveals left, sans "ROI"
   right of the mark. Hold.

## Style

- Purple/lavender aurora gradient background with drifting warm peach glow
  blobs; shifts cooler/lighter toward the end; concentric ripple rings in
  act 4–5.
- Glassmorphism: translucent white frosted cards, backdrop blur, 1px light
  border, soft shadow, icon in dark rounded chip, white pill badge with dot.
- Depth of field: distance-from-focus → blur amount. Never a flat scene.
- Camera: one continuous world transform — drift, pan, pull-back; slow-fast-
  slow phrasing, never static, never uniformly busy.

## Must-haves

- GSAP runtime (single paused timeline, seek-safe, deterministic).
- Designed SFX layered under the motion (whooshes on camera moves, soft
  taps/pops on card arrivals, shimmer on morph, deep swell on the lockup) —
  generated/resolved via /media-use since the reference has no audio.
- Progressive build with review passes per act (no one-shot), verified with
  frame screenshots against the reference sheets.

## Constraints

- Improve on the reference: crisper typography, better easing, real DoF,
  richer background, added micro-interactions (badge dot pulse, icon pops),
  while keeping its pacing DNA.
