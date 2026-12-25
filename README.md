# ASCE 7-22 Roof Components & Cladding Wind Pressure Calculator

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A single-page calculator for components and cladding (C&C) wind pressures on the roofs of low-rise buildings, per ASCE 7-22
Chapter 30, Part 1. It covers gable and hip roofs from flat to 45°, draws the roof zones in proportion to your plan, and reports
every zone at strength level and at ASD.

Live version: <https://oasisengineering.com/free-wind-load-calculator-for-roof-comp-clad/>

**This is a calculation aid.** A licensed engineer confirms every input and result before it is used for design.

## What it does

| | |
|---|---|
| Roofs | Gable and hip, 0° to 45°, mean roof height h ≤ 60 ft |
| Figures | 30.3-2A (θ ≤ 7°), 30.3-2B / 2C / 2D (gable), 30.3-2E / 2F / 2G (hip, with the Note 6 interpolation between 27° and 45°) |
| Inputs | V, exposure, enclosure, roof shape, slope (degrees or rise in 12), mean roof height, plan dimensions, effective wind area, K<sub>zt</sub>, ground elevation |
| Outputs | K<sub>h</sub>, q<sub>h</sub>, zone widths, GC<sub>p</sub> and design pressure per zone (strength and ASD), downward pressure, a live zone drawing, and a table across 10 to 500 sq ft |

Not covered: roof overhangs (Sec. 30.7), parapets, monoslope roofs steeper than 3°, stepped / sawtooth / multispan roofs, open
buildings, buildings over 60 ft, rooftop equipment, tornado loads (Chapter 32).

## Method

- K<sub>h</sub> = 2.41 (z / z<sub>g</sub>)<sup>2/α</sup>, Table 26.10-1, with z not less than 15 ft **in every exposure**.
- K<sub>e</sub> = e<sup>−0.0000362 z<sub>e</sub></sup>, Table 26.9-1.
- q<sub>h</sub> = 0.00256 K<sub>h</sub> K<sub>zt</sub> K<sub>e</sub> V², Eq. 26.10-1.
- p = q<sub>h</sub> K<sub>d</sub> [(GC<sub>p</sub>) − (GC<sub>pi</sub>)], Eq. 30.3-1, K<sub>d</sub> = 0.85, GC<sub>pi</sub> = ±0.18 or ±0.55.
- Not less than 16 psf either way at strength level (Sec. 30.2.2). ASD = 0.6 × strength.
- Zone width a = lesser of 10% of the least horizontal dimension and 0.4 h, not less than 4% of that dimension or 3 ft.
  The low-slope figure (30.3-2A) is laid out from h instead: edge strip 0.6 h, corner L 0.6 h by 0.2 h, Zone 1′ beyond 1.2 h.
- A zone gets a row only if it has area on the roof. The 0.6 h edge strips meet on a low-slope roof 1.2 h wide or less,
  so such a roof has no Zone 1 (and none has a Zone 1′ unless it is wider than 2.4 h); a hip roof needs more than 4a of
  width, and a gable roof up to 27° more than 2a, to have a Zone 1. The page says which zones are missing and why.
- The roof slope must be entered. An empty slope box is an error, not a flat roof.

### Example

V = 160 mph, Exposure C, enclosed, h = 30 ft, slope 3°, A = 10 sq ft: K<sub>h</sub> = 0.981, q<sub>h</sub> = 64.26 psf, and at
strength level Zone 1′ = −59.0, Zone 1 = −102.7, Zone 2 = −135.5, Zone 3 = −184.6 psf. Which of these apply depends on
the plan: at 100 × 50 ft there is no Zone 1′ (50 ft is less than 2.4 h = 72 ft), and at 60 × 20 ft there is no Zone 1
either (20 ft is less than 1.2 h = 36 ft), so the least uplift on that roof is the Zone 2 value.

## How sure are the numbers

`test/cc-wind.test.js` has 335 checks: K<sub>z</sub> against Table 26.10-1, the wall and roof baselines, GC<sub>p</sub> for
every figure, which zones exist on narrow roofs, and the inputs that are refused. `test/cc-wind-diagram.test.js` has 48
more: it reads the zone drawing back from its SVG and compares it, point by point, with the plan of the figure.

Every GC<sub>p</sub> line was checked against the printed ASCE 7-22 figures (Figs. 30.3-1 and 30.3-2A to 2G) and against the equations in the commentary (Tables C30.3-1 to C30.3-9, as corrected by ASCE 7-22 Errata 1 of 20 September 2024). The gable and hip lines above 7° (Figs. 30.3-2B to 2G) were also checked by back-calculating the 2024 IRC Table R301.2.1(1); the test file reproduces 67 printed IRC values to within 0.1 psf across those figures. That table covers 10 to 100 sq ft only, so it does not confirm where a line ends beyond 100 sq ft.

The 2024 IRC table is **not** a check on Fig. 30.3-2A. Its "Gable roof 0 to 7 degrees" block reaches the figure's 500 sq ft values at 100 sq ft, so above 10 sq ft it prints less uplift than Fig. 30.3-2A and Table C30.3-2 give (Zone 3 at 100 sq ft and 180 mph: −46.8 psf printed, −68.7 psf from the figure). This calculator follows the figure, and a test fails if the low-slope lines are changed to match the IRC block.

The zone layouts were checked against the plan views in the same figures: the low-slope layout set by h; the gable layout up to 27° (rake strips and a 2a ridge band in Zone 2, Zone 3 at the ridge ends); the gable layout above 27° (rake strips in Zone 2, a x a corners in Zone 3, ridge in Zone 1); and the single hip layout (Zone 3 along the eaves, Zone 2 a each side of the hips and ridge).

One figure was not among the pages checked: Fig. 30.4-1, walls of buildings over 60 ft. Its values are the long-standing ones (+0.9 to +0.6, Zone 4 −0.9 to −0.7, Zone 5 −1.8 to −1.0, 20 to 500 sq ft). **Open:** ASCE 7-22 Errata 1 replaces the graph of Fig. 30.4-1, and in the replacement these wall lines leave their flat value at 10 sq ft, not 20. The values here are the larger ones between 10 and 500 sq ft. An engineer should confirm the figure before the engine's over-60 ft wall values are relied on (the roof calculator on this page does not use them).

## Files

| File | |
|---|---|
| `index.html` | The calculator, one self-contained file. Open it in a browser, or embed it. Built, do not edit by hand. |
| `src/cc-wind.js` | The calculation engine. No dependencies; works in a browser (`CCWind`) and in Node. |
| `src/cc-wind-diagram.js` | Zone drawings as SVG (`CCWindDiagram`). |
| `src/page.html` | The page around them. |
| `build.py` | `python build.py` writes `index.html`; `python build.py --check` fails if it is stale. |
| `test/cc-wind.test.js` | `node test/cc-wind.test.js` |
| `test/cc-wind-diagram.test.js` | `node test/cc-wind-diagram.test.js` |

## Changelog

**v2.1** (engine 1.2.0, drawing 1.1.0)
- Fixed: a low-slope roof 1.2 h wide or less has no Zone 1, but the page listed a Zone 1 "field" pressure for it, which
  is about a quarter less uplift than the Zone 2 value that applies across such a roof. Zones with no area on the roof
  are no longer listed in the tables or the legend, and a flag says which are missing. The same for narrow hip and
  gable roofs.
- Fixed: the low-slope drawing cut the Zone 3 corner legs along the long edges to half the roof width. On a 60 × 20 ft
  roof with h = 30 ft they were drawn 10 ft long instead of 18 ft, and the "0.6h = 18 ft" dimension line was 10 ft
  long. Each measure is now held to half of the dimension it runs along, and dimension lines are drawn to scale or
  left out.
- Fixed: a missing or non-numeric roof slope was not refused. The engine read it as the 27° to 45° gable figure (or as
  0°), and the page read an empty slope box as a flat roof. Both now stop with an error. Wall pressures computed
  without a slope no longer take the 10% reduction of Fig. 30.3-1.
- Fixed: the engine accepted any roof shape at 7° or less, including a monoslope roof between 3° and 7°. Shapes it
  does not cover are refused at every slope.
- Corrected: the 2024 IRC table is not a check on Fig. 30.3-2A (see above).

**v2.0**
- Fixed: K<sub>h</sub> in Exposure B below 30 ft. v1 held z at 30 ft (K<sub>h</sub> = 0.70); that floor belongs to the
  Chapter 28 envelope procedure, not to components and cladding. Chapter 30 uses z = 15 ft (K<sub>h</sub> = 0.57), so v1
  overstated Exposure B pressures by about 20% for roofs under 30 ft.
- Added: gable and hip roofs above 7°, up to 45°.
- Added: downward (positive) pressure, the 16 psf minimum, ASD values, K<sub>d</sub> shown, a table by effective wind area.
- Fixed: the low-slope zone description and drawing. Fig. 30.3-2A zones are set by h (0.6 h, 0.2 h, 1.2 h), not by a.
- Fixed: monoslope roofs. Fig. 30.3-2A applies to them only up to 3°.
- Fixed: the over-60 ft message now points to Sec. 30.4 and Fig. 30.4-1.
- The drawing is now live and in proportion to the plan.

**v1.0** Low-slope roofs only (Fig. 30.3-2A).

## License

MIT. See [LICENSE](LICENSE).
