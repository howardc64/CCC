# CCC Spacetime Morph (v17)

An interactive 3D/2D visualization of Penrose's **Conformal Cyclic Cosmology (CCC)**. It morphs between a *physical* spacetime diagram and its *conformal (Penrose) compactification*, side by side for two universes:

- **Λ = 0** (matter only) compactifies into a symmetric 45° **null triangle**, with future infinity ℐ⁺ as two null edges meeting at i⁺.
- **Λ > 0** (dark energy, de Sitter) compactifies into a flat **spacelike rectangle**, with ℐ⁺ as a spacelike roof.

The page is a single self-contained HTML file built on [three.js r128](https://threejs.org/) (loaded from cdnjs). No build step is needed. Equations on the Formulas page are typeset with [KaTeX](https://katex.org/).

## Running

Open `ccc-spacetime-morph-v15.html` in a modern browser. It needs internet access once to load three.js from the CDN.

## Controls

| Control | What it does |
|---|---|
| **View Layout** | Top/Bottom shows both universes. Λ = 0 Only and Λ > 0 Only show one large panel. |
| **Conformal Squash** | Slider from 0% (physical coordinates) to 100% (full Penrose compactification). |
| **Auto-Animate** | Sweeps the squash slider back and forth. |
| **Reset View** | Resets rotation and camera zoom. |
| **ƒ Formulas** | Opens a page listing the constants and equations behind the diagram. |
| **Animated Traveling Photon Pulses** | Dots travelling along the light rays. |
| **45° Angle Protractor Reference Grid** | Faint 45° lattice for checking that light rays are at exactly 45°. |
| **Hawking Points & Penrose Labels** | i⁰, i⁺, ℐ⁺ labels and Hawking-point rings. |
| **Mouse drag** | Rotates the scene. |
| **Scroll wheel** | Zooms the camera. |

## Legend

- **Red**: Big Bang floor (t = 0)
- **Dark grey-blue**: comoving galaxy worldlines and constant-time slices
- **Yellow**: light rays (straight 45° lines at 100% squash)
- **Blue**: future infinity boundary (null for Λ = 0, spacelike for Λ > 0)
- **Purple rings**: Hawking points (evaporated black holes)
- **Green or red line above the panel**: next-aeon glue test. Green means the next aeon's Big Bang matches the conformal boundary (Λ > 0 spacelike ℐ⁺). Red means a clash (Λ = 0 null ℐ⁺).

## How it works

### Coordinates and units

- `chi` is the comoving coordinate. One unit is 10 Gly (`GLY_PER_CHI`), so `CHI_MAX = 16` is ±160 Gly.
- `T0 = 13.8` Gyr is today. `T_MAX_PHYS = 40` Gyr is the end of the physical time axis.
- `s ∈ [0, 1]` is the normalized time parameter along each worldline.

### Λ = 0 (matter-only, Einstein–de Sitter)

- Scale factor: `a(t) = (t / T0)^(2/3)`.
- Conformal time (in Gly): `η(t) = 3 · T0^(2/3) · t^(1/3)`.
- Penrose compactification (`getMatterPenroseXY`):
  - `A = atan(K·(η + χ))`, `B = atan(K·(η − χ))`
  - horizontal = `(A − B) / 2`, vertical = `(A + B) / 2`, both scaled so the triangle has base `±CONF_H` and apex height `CONF_H`.
- Light rays are `χ = χ₀ ± η`, which are exactly 45° lines in these coordinates.

### Λ > 0 (de Sitter)

- Scale factor: `a(t) = exp(H · (t − T0))`.
- Conformal time is finite, so the diagram is a rectangle with half-width `CONF_HW_DS = CONF_H · CHI_MAX / ETA_MAX_DS`. This ratio is what makes rays exactly 45°.
- Rays stop exactly where they meet the side edge at `χ = ±CHI_MAX`.

### Morphing

Every point is a linear interpolation (`lerp`) between its physical position and its conformal position, weighted by the squash slider.

## Changelog

**v17**
- The Formulas page now renders equations in textbook notation using KaTeX (loaded from cdnjs).

**v16**
- Λ = 0 light rays are no longer clamped to the comoving grid range, so they cannot pile up on the edge worldline.

**v15**
- Added an **ƒ Formulas** button that opens an overlay with all constants and equations used (Esc, × or a click outside closes it).

**v14**
- Fixed physical light rays in the Λ = 0 panel all collapsing onto one curve at 0% squash. Conformal time in Gly was being added directly to `chi`, which is in units of 10 Gly (added `GLY_PER_CHI`).

**v13**
- Fixed the Λ = 0 Penrose triangle being rotated 90° (horizontal and vertical coordinates were swapped in `getMatterPenroseXY`).
- Fixed the Λ > 0 rectangle width so light rays are exactly 45° (`CONF_HW_DS`), and ray endpoints now land on the side edge.
- Fixed a memory leak: geometries, materials and label textures are now disposed on every scene rebuild.

**v12**
- Initial version provided.

## Known limitations

- The comoving grid covers only `χ ∈ [−16, 16]`, so in the Λ = 0 triangle the Big Bang floor does not reach the i⁰ corners. Raising `K_MATTER` brings it closer.
- Λ > 0 rays use a linear `s` parameterization, so their physical shape (at low squash) is illustrative rather than an exact geodesic integration.
- The scene is rebuilt from scratch on every slider or animation step, which is simple but not optimized for very slow devices.

## Background

This is a teaching illustration, not a research tool. For the CCC proposal itself, see Roger Penrose, *Cycles of Time* (2010).
