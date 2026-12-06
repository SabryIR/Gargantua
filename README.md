# Gargantua

**Procedural Kerr supermassive black hole — a = 0.995, M ≈ 2 × 10⁹ M☉**

A real-time, single-file WebGL2 renderer of a near-extremal Kerr black hole with an edge-on accretion disk, gravitational lensing, and relativistic beaming. Everything is generated in the fragment shader — no meshes, no textures, no external asset downloads (other than three.js from a CDN).

[README em português](https://github.com/SabryIR/Gargantua/blob/main/README.pt-BR.md)

## What you see

- **Elliptical shadow** slightly larger than the Schwarzschild silhouette √3·M ≈ 1.73 M, stretched along the spin-perpendicular axis by the near-extremal-Kerr factor — not a perfect circle.
- **Photon ring**: a sharp, continuous bright annulus computed analytically at ~r = 3M (no post-process duplication can fake or blur it).
- **Edge-on disk from ISCO to ~6 R_S** (≈ 2.7 M – 12 M): because the disk is in the plane of the sky, light from both its near and far sides reaches you after passing through/around the strong-field region, so *both images are visible wrapped around the shadow* — multi-crossing rays even produce extra arcs.
- **Relativistic beaming**: the approaching (near) side is brighter and bluer, the receding side dimmer and redder, via the Doppler factor δ = 1/(γ(1 − β cos θ)).
- **Lensed starfield** sampled along bent photon paths — smooth arcs with no seams or tearing.
- Post FX: ACES tonemapping (compressed, not lifted above black), shadow-gated grain and screen-edge chromatic aberration — nothing can leak into the core.

## Run it

No build step, no install. It is one HTML file:

```sh
git clone https://github.com/SabryIR/gargantua.git
cd gargantua
git checkout -- .   # or just open the html in your browser
```

1. Open `index.html` in any current desktop browser — **Chrome, Firefox, Edge, Safari 16+**, all with WebGL2 and ES-module import-map support.
2. First load needs an internet connection: three.js **r186** is pulled from `unpkg.com` via the inline import map.
3. If a browser refuses module loads from a local `file://` URL, serve it anyway:

```sh
python3 -m http.server 8080   # then visit http://localhost:8080
```

## Controls

| Input | Action |
|---|---|
| Drag / touch-drag | Orbit around the hole |
| Scroll / pinch | Dolly (clamped: you cannot enter inside the photon ring) |
| `Space` | Toggle **AUTO-ORBIT** (cinematic dolly + roll; pauses while you drag, resumes on release) |
| `R` | Reset camera |
| `E` | Re-roll the starfield seed — the sky reshuffles deterministically |

### Panel sliders

| Slider | Range | Default |
|---|---|---|
| SPIN a/M | 0 – 1 | **0.995** |
| DISK BRIGHT | 0.2 – 3 | 1.00 |
| FOV ° | 28 – 75 | 42° |
| EXPOSURE | 0.35 – 2.6 | 1.15 |

**QUALITY** (per-pixel budget — the photon march is the heaviest loop):

| Level | March steps | Render scale | Target |
|---|---|---|---|
| low | 60 | 0.55× | quick preview |
| **medium** *(default)* | 76 | 0.80× | ≥ 50 FPS @ 1080p on a mid-tier laptop iGPU |
| high | 96 | 1.00× | full res, early-out when the ray escapes or r > FAR |

## Rendering pipeline (all inside one fragment shader)

| Pass | What it does |
|---|---|
| `lensingPass` | Photon march + screen-space deflection map; every tunable lives in a named `constants()` block with its physical meaning (`DEFLECT_K`, `DRAG_K` for Kerr frame-dragging shear, …) |
| `diskPass` | Additive layered emission sampled where the bent path crosses the equatorial plane (sign change of z). Near and far crossings are accumulated in one pass by construction. Turbulence sheared in the co-rotating frame (~Keplerian ω ∝ √spin / r¹·⁵) |
| `proceduralEnvironment` | Inline hash-based starfield + fBm nebula, a function of *direction* only ⇒ crisp at any camera position; seeded PRNG (`uSeed`) |
| `photonRing` | Analytic Gaussian annulus — computed once, cannot be duplicated by another render target |
| post FX | Exposure → ACES → shadow-mask-gated grain + chromatic aberration |

Units: **1 unit = M = GM/c²**, so R_S = 2M throughout.

## Deliberate approximations (documented in-source)

- Screen-space deflection law, calibrated to give the GR weak-field deflection α ≈ 4M/b around b ≈ 11M,
- ISCO-anchored disk radii (inner edge ~2.7 M for a = 0.995),
- δ² beaming instead of the full δ⁴ intensity law,
- Inline starfield instead of a cube-map render target.

A self-verification checklist lives in the header comment of the HTML and covers the shadow silhouette, photon-ring sharpness, near+far disk images, beaming direction, seam-free lensed stars, and black-core purity.

## Requirements

- Browser with **WebGL2** (a friendly overlay explains context loss / unsupported WebGL2 / module failure)
- ES modules + import maps (any current browser)
- Network for the three.js CDN on first load
