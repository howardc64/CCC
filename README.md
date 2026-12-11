# CCC Spacetime Morph (v27)

An interactive teaching visualization comparing two **idealized 1+1D cosmological models** and their conformal (Penrose-style) diagrams:

- **Λ = 0: Einstein–de Sitter (EdS)** — a spatially flat, pressureless-matter-only model. Its future conformal boundary is null in the idealized diagram.
- **Λ > 0: pure de Sitter** — an exponentially expanding comparison model. Its future conformal time is finite, giving a spacelike future conformal boundary.

The visualization introduces geometric ideas relevant to Roger Penrose’s **Conformal Cyclic Cosmology (CCC)**. It does **not** establish CCC, calculate a physically complete crossover between aeons, or represent the observed universe’s full radiation–matter–dark-energy history.

## Running

Open `ccc-spacetime-morph-v27.html` in a modern browser on a desktop, tablet or phone. Internet access is needed to load three.js and KaTeX from their CDNs. The file is self-contained; the layout adapts to the screen (see **Using it on a phone** below).

## Controls

| Control | What it does |
|---|---|
| **View Layout** | Show both comparison models or either model separately. On a portrait phone the "Top / Bottom" option is replaced by two tabs (Λ = 0 / Λ > 0). |
| **Diagram Morph** | Linearly blends the physical-coordinate drawing and conformal-coordinate drawing. This is a schematic visual interpolation, not a conformal transformation. |
| **Auto-Animate** | Sweeps the diagram-morph slider back and forth. |
| **Reset View** | Resets rotation and camera zoom. |
| **Guided Tour** | Six-step student walkthrough with Next/Back, arrow keys, or a left/right swipe on the card; Esc or Exit closes it. |
| **Formulas** | Shows the constants and equations used by the visualization. |
| **Animated Traveling Photon Pulses** | Moves dots along the drawn light-ray tracks. |
| **45° Reference Grid** | Shows a faint grid for checking null-ray slopes in conformal coordinates. |
| **Penrose Labels & Hypothetical Hawking-Point Markers** | Shows selected boundary labels and schematic purple rings. |
| **Mouse drag / scroll wheel** | Rotates / zooms the scene. Right-drag or Shift-drag pans. |
| **Touch gestures** | One finger rotates; two fingers pinch-zoom and pan; double-tap resets the view. |

## Using it on a phone

- **Bottom sheet.** On screens up to 700 px wide (and on short landscape screens) the controls become a bottom sheet. Collapsed, it shows the layout tabs, the morph slider and Auto-Animate. **More** expands it to the toggles, legend, Reset View, Formulas and Guided Tour.
- **Portrait: one panel at a time.** Both diagrams stacked would be too small, so portrait phones use Λ = 0 / Λ > 0 tabs. Landscape phones and desktops keep the stacked comparison.
- **Landscape.** The collapsed controls sit in a strip at the bottom; the expanded sheet and the tour card become a left-hand panel, and the diagram uses the remaining space.
- **Fit to screen.** The camera distance is chosen so the widest visible panel fits horizontally. The Λ > 0 panel is wide, so it is small in portrait; pinch to zoom, or rotate the phone for a larger view. The first time the Λ > 0 panel is shown in portrait, a dismissible hint suggests rotating the phone (shown once per session, auto-hides after about 9 s).
- **Labels.** Text labels are HTML overlays with a fixed size, so they stay readable at any zoom. On small screens the long labels are shortened and the "window edge" labels are hidden; the full wording is in the legend.
- **Guided Tour.** The tour card replaces the control sheet while it runs.
- **Formulas.** On small screens the Formulas page is full-screen with a sticky close button, and wide tables and equations scroll sideways.
- **Battery.** The scene is drawn only when something changes or is animating, the pixel ratio is capped at 2, and idle photon animation is limited to about 30 fps on small screens.

## Legend and interpretation

- **Red floor:** the beginning of the plotted interval, \(t=0\). It is a Big Bang singularity in the EdS model, but **not** in the pure de Sitter model used here.
- **Dark grey-blue lines:** comoving worldlines and constant-time slices.
- **Yellow lines:** light-ray tracks. In conformal coordinates, null rays are drawn at 45°. In the physical view they fade toward a dashed line marking the end of the plotted interval (40 Gyr); the rays do not physically end there.
- **Blue boundary:** the future conformal boundary; null in the EdS comparison and spacelike in the pure de Sitter comparison.
- **Purple rings:** arbitrary illustrative markers for hypothetical Hawking-point locations. They are not calculated predictions.
- **Neutral line and label above the panel:** a schematic boundary-character comparison only. It is **not** a CCC matching test.

## Models and coordinates

### Shared units

- \(\chi\) is a comoving coordinate; one unit corresponds to 10 Gly (`GLY_PER_CHI`).
- \(T_0=13.8\) Gyr is the reference present time used to normalize the EdS scale factor and the de Sitter exponential.
- \(T_{\max}=40\) Gyr is the end of the finite physical-time plotting interval.
- Natural units \(c=1\) are used: one Gyr of light-travel time is numerically one Gly, so \(\eta(t)\) computed with \(t\) in Gyr is a comoving distance in Gly, and \(\ell=10\) Gly converts it to grid units. The compactification constant \(K=0.14\) has units of inverse grid units, and the display scale \(c_s=0.09\) converts comoving grid distance times \(a\) into screen units (it is not the speed of light).
- Display widths and heights are chosen for legibility; they are not physical measurements and should not be compared across the physical and conformal drawings.

### Λ = 0: Einstein–de Sitter comparison

The scale factor is

\[
a(t)=\left(\frac{t}{T_0}\right)^{2/3},
\qquad
\eta(t)=\int_0^t\frac{dt'}{a(t')}=3T_0^{2/3}t^{1/3}.
\]

Here conformal time is converted from Gly to the same grid units as \(\chi\) by dividing by 10 Gly. The null coordinates used for the idealized compactification are

\[
A=\arctan[K(\eta+\chi)],\qquad
B=\arctan[K(\eta-\chi)].
\]

The conformal-time sweep is evaluated with a **finite numerical cutoff** (about \(4\times10^3\) grid units) that approximates \(\eta\to\infty\); it never reaches infinity. The same cutoff constant is used for the time slices and the light rays.

The displayed idealized causal diagram has a triangular outline: the two sloping edges are future null infinity \(\mathscr I^+\), meeting at future timelike infinity \(i^+\). Spatial infinity \(i^0\) belongs to the idealized diagram, but the finite set of plotted comoving worldlines does not reach those corners.

This EdS model is a mathematical comparison, not a realistic description of our universe and not a competing CCC cosmology.

### Λ > 0: pure de Sitter comparison

The scale factor used is

\[
a(t)=e^{H_\Lambda(t-T_0)},\qquad H_\Lambda=0.078\;\mathrm{Gyr}^{-1}.
\]

Conformal time in grid units is

\[
\eta(t)=\frac{e^{H_\Lambda T_0}(1-e^{-H_\Lambda t})}
{H_\Lambda\ell},\qquad \ell=10\;\mathrm{Gly},
\]

with limiting value

\[
\eta_\infty=\lim_{t\to\infty}\eta(t)
=\frac{e^{H_\Lambda T_0}}{H_\Lambda\ell}
\approx 3.76.
\]

At the finite display cutoff \(t=40\) Gyr, the model reaches about 95.6% of this limiting conformal time. The conformal roof is placed at the true \(t\to\infty\) limit, not at \(t=40\) Gyr.

In the conformal drawing the height of an event at cosmic time \(t\) is exactly
\[
Y=H\,\frac{\eta(t)}{\eta_\infty},
\]
and the roof \(Y=H\) is \(\mathscr I^+\) (\(t\to\infty\)). Time slices, worldlines, and light rays are all parameterized by this conformal fraction. The physical drawing only shows \(t\le40\) Gyr, so events beyond that (the last ≈4.4% of conformal time) are held at their 40 Gyr position there.

**Important model limitation:** this is pure de Sitter expansion extrapolated back to \(t=0\). Since \(a(0)=e^{-H_\Lambda T_0}>0\), its red floor is only the beginning of the plotted interval; it is not a Big Bang. A realistic cosmological history would include radiation and matter eras before late-time Λ domination.

**Important diagram limitation:** the rectangle covers only the finite comoving window \(-8\le\chi\le8\). Its vertical sides are window edges, not spatial infinity, and it is not a complete spatial compactification.

### Light rays

In conformal coordinates, radial null rays obey

\[
\chi(\eta)=\chi_0\pm\eta.
\]

The display scales are chosen so these tracks have 45° slopes in the conformal drawings. The finite physical-time view and the limiting conformal diagram do not depict precisely the same final events.

## What the morph slider means

The slider linearly interpolates screen positions between two constructions:

\[
\mathbf P(m)=(1-m)\mathbf P_{\rm phys}+m\mathbf P_{\rm conf}.
\]

This is **not** a conformal transformation, and intermediate frames are not exact physical spacetime diagrams. In particular, the physical view stops at 40 Gyr while the conformal construction represents the limiting future. The slider is intended to help learners compare representations, not to imply that every point is the same event throughout the animation.

## CCC: what the visualization can and cannot show

CCC proposes that the remote future of one aeon can be conformally related to the Big Bang of a subsequent aeon. A spacelike future conformal boundary is an important geometric ingredient in the proposal. But the boundary’s causal character alone does **not** prove that a smooth, physically meaningful crossover exists. Further mathematical and physical conditions—including the behavior of the conformal factor, geometry, matter fields, and gravitational degrees of freedom—must be addressed.

The neutral boundary marker in the scene is therefore only a comparison of boundary character. It is not a pass/fail test, and it does not calculate or demonstrate the next aeon.

## Hypothetical Hawking points

The purple rings are fixed illustrative markers. They are not calculated from black-hole masses, evaporation times, positions in a previous aeon, or a model of the next aeon’s cosmic microwave background (CMB). CCC has proposed possible CMB signatures associated with black holes from a previous aeon, but such claims remain disputed and are not established evidence for CCC. The markers visualize an idea; they are not observational predictions.

## A note on conformal scale

A conformal rescaling changes metric scale while preserving angles and causal structure. A conformal diagram is useful for seeing light cones, causal reachability, and the causal character of boundaries, but it does not preserve physical lengths, areas, or elapsed proper times. The display dimensions are arbitrary.

## Known limitations

- Both cosmologies are simplified idealized models; neither is a precision fit to observed cosmological parameters or the full thermal history of our universe.
- The EdS comoving grid is finite even though the idealized Penrose diagram includes spatial infinity.
- The de Sitter panel is a finite comoving window, not a full spatial compactification.
- Any physical-coordinate drawing of a never-ending history must stop somewhere. The window end (`T_MAX_PHYS`, 40 Gyr) is marked with a dashed line; raising it shows more of the history but compresses the early part of the diagram.
- The physical-time interval ends at 40 Gyr; the de Sitter conformal roof is the mathematical \(t\to\infty\) limit.
- In the Λ = 0 panel the physical drawing (sampled up to 40 Gyr) and the conformal drawing (swept toward infinite conformal time) use different parameterizations, so points drawn at the same slider position are not the same events. In the Λ > 0 panel they are the same events for \(t\le40\) Gyr.
- The morph slider is a linear visual blend, not a coordinate transformation.
- Hawking-point rings are schematic and arbitrary.
- Performance may still vary on slower devices. The geometry is built once and only vertex positions are updated when the morph changes, but the photon pulses keep the scene animating unless they are switched off.
- In portrait on a phone the Λ > 0 diagram is small because it is a wide rectangle (about 2:1); the touch-gesture zoom is intended to compensate.

## Changelog

**v27** — Mobile-friendly revision; the physics and diagram geometry are unchanged.
- Added the viewport meta tag, dynamic-viewport heights and safe-area padding.
- Touch support through Pointer Events: one-finger rotate, two-finger pinch-zoom and pan, double-tap reset (mouse right-drag/Shift-drag now pans).
- Control panel becomes a collapsible bottom sheet on small screens, with larger tap targets and a larger slider thumb; unchanged floating panel on desktop.
- Camera distance is fitted to the viewport and visible layout; portrait phones show one panel at a time (tabs), landscape and desktop keep the stacked view.
- Scene is no longer rebuilt on every slider change or animation frame: lines are created once and blended in place, which removes the per-frame geometry and texture allocation.
- Text labels are HTML overlays instead of canvas-texture sprites, so they stay legible; shorter wording on small screens, and the long dashed-line note is also in the legend.
- Rendering only when needed, pixel ratio capped at 2, light throttling of idle animation on phones; morph animation speed no longer depends on frame rate.
- One-time "rotate for a wider view" hint when the wide Λ > 0 panel is shown in portrait; all buttons are at least 44 px tall on small screens, and hover styles apply only on devices that can hover.
- Guided Tour is a full-width card on phones (hides the control sheet, swipe to navigate); Formulas page is full-screen on phones with a sticky close button and scrollable tables.

**v26** — Formulas page and code brought into exact agreement. The Λ = 0 conformal-time sweep is now described as a finite numerical cutoff approximating η → ∞ (it was written as a limit that is never actually reached). The time slices and light rays previously used two slightly different sweep constants (0.4992 and 0.4995); both now use a single constant, 0.4995. The page and README also state the natural-unit convention (c = 1, ℓ = 10 Gly), that K has units of inverse grid units, and that the display scale c_s is not the speed of light.

**v25** — The physical view now makes clear that light rays ending at the top are cut off by the finite plotted time window (40 Gyr), not by physics. A dashed line labelled "t = 40 Gyr: end of plotted interval (rays continue)" marks the window edge, and rays fade toward it. Both disappear as the diagram morphs toward the conformal view, where rays run on to ℐ⁺.

**v24** — Fixed a mismatch between the Formulas page and the code in the Λ > 0 panel. The page gave the conformal height as \(Y=H\,\eta(t)/\eta_\infty\), but worldlines and time slices were drawn with a different, schematic curve. All Λ > 0 geometry (worldlines, slices, light rays, roof) now uses the true conformal fraction \(\eta/\eta_\infty\), so the printed formula is what is drawn and a given event appears at the same place in both views for \(t\le40\) Gyr. Rays remain exactly 45°. Time slices are spaced uniformly in conformal time within the 40 Gyr window. The Formulas page and this README state that events beyond 40 Gyr are held at their 40 Gyr position in the physical drawing.

**v23** — scientific-accuracy revision
- The Λ > 0 conformal roof is placed at the true `t → ∞` limit (`η∞ ≈ 3.76` grid units), not at the 40 Gyr plotting cutoff, which reaches only about 95.6% of it.
- The red floor in the pure de Sitter panel is labelled as the beginning of the plotted interval, not a Big Bang (the legend notes that the floor is a Big Bang only in the Λ = 0 model).
- The green/red "glue test" is replaced by a neutral grey boundary-character comparison with an explanatory label; it is not a CCC matching test.
- Panels renamed "Einstein–de Sitter comparison" and "Pure de Sitter comparison"; the Λ > 0 rectangle is labelled as a finite χ window (−8 ≤ χ ≤ 8) with "window edge" labels instead of i⁰.
- The squash slider is renamed "Diagram Morph (schematic)" and described as a visual blend, not a conformal transformation; the endpoints do not show the same events.
- Hawking-point rings are labelled as hypothetical and illustrative.
- Guided tour wording qualified throughout; Formulas page gains caveats and a note on conformal scale.
- README rewritten (it previously named an out-of-date file).
- An alternative v23 that used a matter + Λ history with a true Big Bang is archived as `ccc-spacetime-morph-v23-matter-lambda.html` (with `README-v23-matter-lambda.md`).

**v22** — Added the Guided Tour (six steps).

**v21** — Λ > 0 light rays derived from conformal time: `χ(η) = χ₀ ± η` with the closed-form `η(t)`, and the conformal height made proportional to conformal time so rays are exactly 45°. Photon pulses timed uniformly in conformal time. Λ > 0 ray origins ±4, ±2, 0.

**v20** — Λ > 0 comoving grid widened to ±210 Gly so that no ray was clipped at the grid edge (superseded in v21 by a ±80 Gly grid).

**v19** — Photon pulses advance at a uniform cosmic-time rate (rays ending early at the grid edge no longer play back faster). Formulas page clarified: units of η, the recession term in `dX/dt`, and a note on scale.

**v18** — Physical diagram made narrower (`SPACE_SCALE` 0.23 → 0.09), identical for both panels.

**v17** — Formulas page typeset with KaTeX.

**v16** — Removed the clamp on Λ = 0 physical light rays.

**v15** — Added the ƒ Formulas button and overlay.

**v14** — Fixed Λ = 0 physical light rays collapsing onto one curve (conformal time in Gly was added directly to χ, which is in units of 10 Gly; added `GLY_PER_CHI`).

**v13** — Fixed the Λ = 0 Penrose triangle being rotated 90° (swapped coordinates), made Λ > 0 rays exactly 45° with the correct rectangle width and edge-ending rays, and fixed a memory leak (geometries, materials and textures are now disposed on rebuild).

**v12** — Initial supplied version.

## Background

This is a teaching illustration, not a research tool. For CCC itself, consult Roger Penrose’s *Cycles of Time* (2010) and current peer-reviewed literature. CCC remains a speculative cosmological proposal; the mathematical properties of conformal diagrams should be distinguished from claims that CCC describes the actual universe.
