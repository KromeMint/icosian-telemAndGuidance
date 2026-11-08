# icosian-telemAndGuidance

**Telemetry and guidance on the icosian lattice.** Branched `080610Z NOV 26` from
[`icosian-lattice-computer`](https://github.com/KromeMint/icosian-lattice-computer); the RTL
dependency `fib_lane_shift.sv` comes from
[`icosian-216-coresident`](https://github.com/KromeMint/icosian-216-coresident).
Repo is **PRIVATE**, matching both parents.

⛔ **WHY THIS IS A SUBTREE AND NOT A FULL-HISTORY FORK.** The parent repo tracks 5 files in the
cryptanalysis-adjacent lane (`factoring_benchmark`, `factoring_handoff`, `golden_lucas_factor`,
`rsa2048_probe`, `rsa2048_framework_try`). Carrying them into a repo **labelled guidance** is
precisely the export-classification trigger `IAM_3` §5 names. **Verified: 0 cluster files
present here.** Provenance is by pointer, not by dragging the lane along.

## THE REPRESENTATION

**state = (DIRECTION = a label on the 600-cell, RADIUS = two ℤ[φ] limbs `a + b·φ`)**

| need | native form | cost |
|---|---|---|
| propagation / rotation | **the tick**, `C(q) = g₅·q·g₆` | group closure, 0 LUT |
| `×φ`, `×φ⁻¹` | `golden_mul_cp` with CA/CB as **elaboration constants** | **a wire and one add** |
| `sqrt` | halve an **even** exponent | an exponent shift |
| `1/r²`, `1/r³` | exponent negate / negate-and-triple | adds, 0 DSP |
| plane change | relabel | a permutation |
| radial Δv | exponent step | an add |

## MEASURED

**`orbit_engine.sv`** — OOC synth, `xck26`:
```
W=21   LUT 1,326   FF 1,281   DSP 0   BRAM 0   SRL 0   CARRY 4
       WNS +7.871  WHS +0.133          469.704 MHz
30 ticks/revolution -> 63.87 ns/orbit -> 15.66 M orbits/s per instance
```

**Speed vs references implemented and timed on the same CPU** (no library figures from memory;
`sgp4`/`poliastro` are not installed here):

| method | per orbit | force model |
|---|---|---|
| **this engine** | **63.87 ns** | **NONE** |
| two-body Kepler, analytic | 1.4704 µs | none |
| Kepler + secular J2 (SGP4-class) | 2.1476 µs | secular J2 |
| Cowell RK4 +J2, 1000 steps | 34,590.98 µs | full J2 |

**Drift:**

| | 1 orbit | 10 orbits | 100 orbits |
|---|---|---|---|
| Cowell RK4 `dE/E` | 2.550e-07 | 2.537e-05 | 1.483e-03 |
| **this engine, angular** | **EXACTLY 0** | **EXACTLY 0** | **EXACTLY 0** |

Angular drift is exactly zero at 1, **200 (in RTL, 6,000 ticks)** and 1,000 revolutions.
Radial error is quantization only — **identical at orbit 1 and orbit 50.**
⇒ **The difference is the shape of the error, not its size at t=0.** A numerical propagator has
fine resolution and a secular term; this has coarse quantization and **no secular term at all**,
because a permutation cannot drift.

**Pointing** — all 8,214,570 four-node bases searched: **22.39% are degenerate.** The 600-cell
contains **exactly-orthonormal 4-frames** (`cond = 1.000000`): `(26,60,76,118)`,
`(15,22,88,99)`, `(68,76,95,116)`, `(64,85,89,114)`, `(29,34,54,113)`.
Best measured: **0.0465° = 167 arcsec** at limb bound 1024.

**Range** (half-gap = worst-case snap error): 12 limbs → 13.0 km at GEO · 16 → 0.73 km ·
20 → 0.04 km.

## ⛔ WHAT IS *NOT* MEASURED — read this before quoting anything above

* **No force model at all.** No J2, no drag, no third body, no SRP. The Cowell rows above do
  real perturbed gravity; this does a closed lattice walk. **The speed figures are not a claim
  that this replaces a propagator.** This is the real gap and it is not a speed problem.
* **The reference timings are Python.** An optimized C SGP4 is ~3–5× faster than the 2.15 µs
  measured here, so the honest multiple against production SGP4 is **7–10×, not 34×**.
* **No place-and-route, no bitstream, nothing on silicon** for `orbit_engine`. OOC synth only.
* The "88 instances → 1,377.8 M orbits/s" ceiling is an upper bound **from LUT count alone** —
  no routing, no power. **Do not quote it as a result.**
* The 167-arcsec pointing figure is a **host** calculation; the four-node reconstruction is
  **not in `orbit_engine`**, which carries a single label.

## LAYOUT

```
guidance/   the measurement scripts and dated write-ups 00..07
rtl/        orbit_engine.sv (generated) · tb_orbit.sv · tb_full_orbit.sv
            fib_lane_shift.sv · golden_mul_cp.sv   (dependencies, copied with provenance)
analysis/   exact_vs_float_gn_solve.py · golden_cg_width_growth.py
results/    raw synth and sim logs, dated
```

Every write-up in `guidance/` carries its own retractions. There are several, and they are the
point: `01` → `02` → `03` is the same error corrected three times (measuring the nearest
*element* when the machine offers the nearest *combination*).
