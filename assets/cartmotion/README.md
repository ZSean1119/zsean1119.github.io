# Motor Speed Control — Deliverable 1 (Individual)

**ME 360 — Electromechanical Design | Fall 2026**

## Project objective
Design and simulate a wheeled cart that transports a 12-inch-tall unsupported aluminum bar 10 feet outbound and 10 feet back in minimum time, without tipping.

## Simulation summary
- Simulated full-cycle time: **about 7.75 s** (user-reported fastest earlier: 7.73 s; updated distance graph spans about 7.75 s).
- Outbound displacement: **about 120 in (10 ft)** from updated graph; returns to starting position.
- Theoretical acceleration threshold: **32.17 in/s² (0.817 m/s²)** using bar height 12 in and width 1 in.
- Piecewise-linear motor command: 0 RPM at 0 s; +240 RPM at 1.93 s; 0 RPM at 3.86 s; −240 RPM at 5.79 s; 0 RPM at 7.72 s.
- Wheel diameter considered: **5.16 in**.
- Bar did not tip during the simulation (user observation; not independently validated from the plots).

## Stages
1. **Theoretical acceleration:** Derived a_max = gb/h using a simplified tipping model. See `theoretical-acceleration.pdf`.
2. **Assembly creation:** Modeled platform, bar, floor, wheels and axles in SolidWorks. See `initial-assembly-motion.mp4` and included CAD ZIP.
3. **Motion modeling:** Examined dynamic response using reaction-force plots; the specific plotted reaction-force component was not documented.
4. **Rotary motor and wheels:** Used a wheeled-cart assembly with a rotary motor profile.
5. **Optimal velocity profile:** Used a symmetric accelerate/decelerate/reverse command and checked displacement and velocity plots; final animation in `final-cart-motion.mp4`.

## Files
- `solidworks-assembly-and-parts.zip` — six supplied SolidWorks files (one assembly and five parts). Whether the motion-study data reopens correctly depends on SolidWorks configuration.
- `theoretical-acceleration.pdf` / `.png` — supplied handwritten derivation.
- `linear-velocity-plot.png`, `reaction-force-plot.png`, `displacement-plot.png`, `motor-velocity-function.png` — supplied graphs/screenshots.
- `initial-assembly-motion.mp4` and `final-cart-motion.mp4` — supplied videos.
- `project-cover.jpg` and `initial-assembly-still.jpg` — derived from the supplied videos for website display.

## Notes / honest limitations
This is the **individual simulation deliverable**, not the team physical-prototype result. The project files and screenshots support the reported numbers, but independent proof of the bar's stability, exact reaction-force meaning, and the Stage 3 tipping threshold was not provided. The assignment also requests original design concept sketches; add them here if available.
