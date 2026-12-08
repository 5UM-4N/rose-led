# Rose LED · Rain on Glass

Zero dependencies — one HTML file, no images, no libraries, no build step.

## Preview

https://github.com/5UM-4N/rose-led/raw/main/rose-led.mp4

- Interactive page: open `index.html` (or `rose-led.html`) in any modern browser.

## Tech Stack

| Layer | How it works |
| --- | --- |
| **3D rose** | Hand-written 3D math on Canvas 2D. Eric Ludlam's parametric rose surface sampled into ~1,300 × 58 vertices, with 8 morph states for the bloom. Normals via finite differences; per-vertex albedo/edge masks. |
| **LED renderer** | ~10k procedural point sprites drawn from radial gradients. Perspective projection, painter's-algorithm depth sort, normal-based culling + velvet lighting, depth fade, twinkle, seedable power-on order. |
| **Stem / leaves / thorns** | Procedural parametric grids with normals, no models: curved stem tube, three leaves with curling edges + veins, sepals, thorns. |
| **Bloom glow** | Second half-res canvas, blurred (18 px), boosted, composited with `mix-blend-mode: screen`. |
| **Glass + rain** | Third canvas. Droplets are real lenses: clip an ellipse, then sample the scene canvas mirrored, zoomed, brightened and darkened. Plus mist, condensation beads, sliding rivulets with wet trails, rain impacts, ripples, sparkle. |
| **Interaction** | Pointer wipes the glass, click spawns a drop; `prefers-reduced-motion` supported. |
| **Loop** | `requestAnimationFrame`, clamped delta time, eased bloom timing, slow camera drift and breathing. |

## Author & Social

- **Suman Luitel** — [GitHub (@5UM-4N)](https://github.com/5UM-4N)
