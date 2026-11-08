# icosian-telemAndGuidance

**Telemetry and guidance on the icosian lattice.** Branched `080610Z NOV 26` from
[`icosian-lattice-computer`](https://github.com/KromeMint/icosian-lattice-computer); the RTL
dependency `fib_lane_shift.sv` comes from
[`icosian-216-coresident`](https://github.com/KromeMint/icosian-216-coresident).
Repo is **PRIVATE**, matching both parents.

**CURRENT STATE: `080906Z NOV 26`.** Post-route numbers measured; position reads off the
Re=0 belt tap; **the `vs TRUTH` accuracy column is WITHDRAWN**; the native two-body potential is
**nine literals** derived from the Field Equations' F3/R6/R7.

⛔ **READ [`DTG-CORRECTIONS.md`](DTG-CORRECTIONS.md) BEFORE TRUSTING ANY FILENAME DATE HERE.**
Six artifacts in this repo carry stamps that were ahead of the clock. The measurements are
unaffected; the labels are wrong, in the one direction that matters.

⚑⚑ **THERE IS NOW A VALID PROPAGATOR TEST — `M25`, `guidance/tg_tick_propagator.py`.** It
advances state by the **tick**: 30 literal anchors on mean anomaly, a cubic **difference stack**
between ticks, integer carry accumulators for secular drift. No `kep2cart`, no Newton at runtime,
and **no shared function with its reference** (verified by grepping the code with docstrings
stripped). **At exact tick epochs: 0.165 m, ZERO accumulation over 100 revolutions, ~10 µs
regardless of span.**
⛔ The older comparison table further down is still the **readout** measurement — its IAM row
shares `secular()`/`kep2cart()` with the row it is compared against. Read M25 for propagation.

⛔ **WHY THIS IS A SUBTREE AND NOT A FULL-HISTORY FORK.** The parent repo tracks 5 files in the
cryptanalysis-adjacent lane. Carrying them into a repo **labelled guidance** is precisely the
export-classification trigger `IAM_3` §5 names. **Verified at every push: 0 cluster files
present here.** Provenance is by pointer, not by dragging the lane along.

---

## MILESTONE LOG — newest first, nothing deleted

| milestone | DTG | what it established |
|---|---|---|
| [`M24`](MILESTONES/M24-NATIVE-TWO-BODY-IS-THE-RESOLVENT-approx080855Z.md) | `~080855Z` | **The native two-body potential is the RESOLVENT — nine literals, rational, exact.** From F3/R6/R7. Not `1/\|Δr\|²`: it changes sign at the belt. |
| [`M23`](MILESTONES/M23-CAUSAL-FIELD-APPLIED-TO-FORCE-approx080850Z.md) | `~080850Z` | The causal field applied to force: the contact term gains **range, 12 → 119 nodes** over 8 graded shells. |
| [`M20` (216 repo)](MILESTONES/M20-CAUSAL-PAIR-216REPO-080831Z.md) | `080831Z` | The **causal / fan-out pair** built into the SPARE slot: 52 LUT, net −65, fmax unchanged, READ-ONLY (32/120 collide). |
| [`M22`](M22-AUDIT-TRUTH-COLUMN-WITHDRAWN-080752Z.md) | `080752Z` | **Audit of M21 on the CO's four decisive checks. The `vs TRUTH` column is withdrawn; non-accumulation is upheld by slope over all 100 revolutions.** |
| [`M21`](M21-POST-ROUTE-BELT-TAP-080727Z.md) | `080727Z` | **Post-route fmax for both engines. Position is the Re=0 belt tap, and the certificate is `[1,−φ,1,−1]`.** Retracts two M20 claims. |
| [`M20`](M20-FOUNDATION-080655Z.md) | `080655Z` | The foundation: `K = 1/R²` from a commutator, GM not external, the native force model, the engines. |
| `guidance/00`–`08` | `080432Z`–`080640Z` | The working write-ups, each carrying its own retractions. |

⛔ **`guidance/01` → `02` → `03` is the same error corrected three times** (measuring the
nearest *element* when the machine offers the nearest *combination*). That sequence is kept
deliberately. **M21 §2.1 is a fourth instance of it at a higher level** — see below.

---

## ⛔⛔ SUPERSEDED CLAIMS — this table is the first thing to read

Every row was stated in this README or in M20 and is **no longer current.** The old text is
preserved in its milestone; this is the pointer forward.

| claim, as published | status | current value | where |
|---|---|---|---|
| `orbit_engine` **469.704 MHz** | **synth-only** | **188.715 MHz post-route** | M21 §1 |
| `perturb_unit` **570.451 MHz** | **synth-only** | **473.934 MHz post-route** | M21 §1 |
| the native force field is +53 LUT, **zero timing cost** | ⛔ **RETRACTED** | +53 LUT stands; **−48.8 MHz (−20.5%)** | M21 §0 |
| **63.87 ns/orbit** | scaled to the routed clock | **158.9 ns/orbit** | M21 §0 |
| pointing **167 arcsec**, from orthonormal 4-frames | superseded | **0.119 arcsec** from the belt tap | M21 §2.5 |
| "**No force model at all.** No J2, no drag…" | superseded by M20 | native force model built; **secular** J2 only | M20 |
| "No place-and-route, nothing on silicon" | **half closed** | routed; **still nothing on silicon** | M21 §1 |
| the **`‖Δr‖ vs TRUTH` column**, all nine cells | ⛔ **WITHDRAWN** | it measures a rate error in my harness initialisation, not either propagator | M22 §C |
| "IAM and SGP4-class agree against truth to 0.5 m out of 5,345 km" | ⛔ **WITHDRAWN as evidence** | the agreement is real but proves only a shared *initialisation*, known by construction | M22 §C |
| the MODEL column is "**the engine's** own contribution" | ⚠ **NARROWED** | it is the **readout's** contribution; the tick never advanced state | M22 §A |
| non-accumulation, from first-vs-last | ⚑ **UPHELD, strengthened** | now by slope over all 100 revolutions | M22 §D |

---

## THE REPRESENTATION

**state = (DIRECTION = a label on the 600-cell, RADIUS = two ℤ[φ] limbs `a + b·φ`)**

| need | native form | cost |
|---|---|---|
| propagation / rotation | **the tick**, `C(q) = g₅·q·g₆` | group closure, 0 LUT |
| `×φ`, `×φ⁻¹` | `golden_mul_cp`, CA/CB as **elaboration constants** | **a wire and one add** |
| `sqrt` | halve an **even** exponent | an exponent shift |
| `1/r²`, `1/r³` | exponent negate / negate-and-triple | adds, 0 DSP |
| plane change | relabel | a permutation |
| radial Δv | exponent step | an add |
| **position readout** | **4 Re=0 belt taps, one per tick loop** | **4 fixed wires, no address** |
| **readout certificate** | **`[1, −φ, 1, −1]`** | **an add/sub tree, no multiplier** |

---

## MEASURED — POST-ROUTE

`xck26-sfvc784-2LV-c`, OOC, 10 ns clock, `-no_srlextract`. Script: `scripts/route_guidance.{tcl,sh}`.

| design | LUT | FF | DSP | BRAM | SRL | WNS | WHS | synth | **post-route** |
|---|---|---|---|---|---|---|---|---|---|
| `orbit_engine` FORCE_EN=1 | 1,379 | 1,281 | 0 | 0 | 0 | +4.701 | +0.085 | 469.704 | **188.715 MHz** |
| `orbit_engine` FORCE_EN=0 | 1,326 | 1,281 | 0 | 0 | 0 | +5.790 | +0.085 | 469.704 | **237.530 MHz** |
| `perturb_unit` | 294 | 177 | 0 | 0 | 0 | +7.890 | +0.118 | 570.451 | **473.934 MHz** |

⛔ **The positive control ran first**: the flow reproduced the recorded `080625Z` synthesis
**exactly** before any post-route figure was accepted. DSP cross-checked 0 by two independent
instruments. **The wall is `place_design`, not `route_design`** — 469.704 → 226.757 at place,
recovering only to 229.410 at route.

⛔ **The generics are not optional.** `-generic W=21 -generic NC=30 -generic FORCE_EN=1`.
Omitting them builds the RTL defaults (1,319 LUT) instead of the recorded design (1,379 LUT),
and that mistake produced a wrong published number before it was caught. No synth or route
script existed in-repo until M21; the original was a heredoc in `/dev/shm` and is gone.

---

## POSITION FROM THE BELT TAP

Prediction stated in prose **before** the code ran: every belt node has `Re = 0`, and four
vectors in the `Re=0` hyperplane cannot span R⁴. That is not a defect — **physical position *is*
a 3-vector and R³ is exactly what the Re=0 subspace is.**

```
tick loops                     : 4 of size 30
Re=0 belt                      : 30 nodes       per loop {0:4, 1:6, 2:6, 3:14}
minimal tap [45,47,49,52]      : all Re=(0,0), one per loop, all four covered
ways to pick one per loop      : 2016  (= 4*6*6*14)        <- reproduces his 231330Z

[PASS] the 30-node belt spans EXACTLY rank 3, not 4
[PASS] the minimal tap spans EXACTLY rank 3
[PASS] the POLE PAIR carries the scalar axis, rank 1   (node 0 = (-2,0), node 119 = (+2,0))
[PASS] CONTROL: swap a belt node for a pole -> rank jumps to 4
```

⇒ Four taps determine a 3-vector with **one redundant equation**, and that redundancy is a free
certificate. Verified in **exact ℤ[φ] integers**, all four quaternion components:

```
n = [1, -phi, 1, -1]        sum_i n_i * b_i == (0,0) in EXACT Z[phi], every component
```

The null space of a rank-3 map on four vectors is **1-dimensional**, so the relation is **unique
up to scale.** Control: perturb one coefficient (`−1 → −φ`) and it breaks. **Not fitted, not
stored, not a table — and a verdict with no reference arm and no stored copy.**

**Pointing:** `0.119 arcsec = 4.04 m at 7,000 km` on 24-bit limbs.
Control: the best **single** belt node over 300 targets is **1.085°** — the tap *set* is the
mechanism, not the width.

⛔ **§2.1 of M21 is the fourth instance of this repo's signature error.** M20's 167 arcsec came
from searching all **8,214,570** four-node subsets for numerical *conditioning* — a criterion
invented here. The architecture already names the tap, and `rtl/manip216_top.sv` in the sibling
repo already **wires** it (`tap1 = slot 45  // an Re=0 node`) and already freezes the tick with
the `run` gate on a mod-30 phase counter. **Both mechanisms proposed as "next to build" were
already built.**

---

## IAM vs ESTABLISHED PROPAGATORS

> ⛔⛔⛔ **READ [`M22`](M22-AUDIT-TRUTH-COLUMN-WITHDRAWN-080752Z.md) BEFORE QUOTING THIS SECTION.**
> The **`vs TRUTH` column is withdrawn.** Its 54.9 km is **along-track** (54,865.5 of 54,866.0 m),
> grows exactly linearly, and **one mean-motion scalar of `1.1521 × J2` removes 99.89% of it** —
> a rate error in my own initialisation, not a property of either propagator and not the lattice.
> The **`vs MODEL` column stands**, but it is the **readout's** contribution: `iam()` and
> `sgp4ish()` call the same `secular()` and `kep2cart()`, so **the tick never advanced state.**
> There is as yet **no measurement of the lattice as a propagator** — only of its readout.

Identical ICs (a=7000 km, e=0.001, i=51.6°), identical force model, identical spans.
`guidance/tg_belt_compare.py`.

⛔ **TWO REFERENCES, because one cannot separate model error from representation error.**
`TRUTH` = full-J2 RK4, converged (20k→40k steps move the state 0.000000 m).
`MODEL` = the exact secular-only solution in double precision — **the dynamics both the IAM
engine and the SGP4-class propagator implement.**

| span | propagator | ‖Δr‖ vs TRUTH | ‖Δr‖ vs MODEL | ‖Δv‖ vs MODEL (m/s) | wall |
|---|---|---|---|---|---|
| 1 orbit | **IAM (belt tap, K=32)** | 54,865.9 m | **0.543 m** | 0.002866 | 258.9 µs |
| | SGP4-class analytic | 54,866.0 m | 0.000 m | 0.000000 | 20.7 µs |
| | Cowell RK4 1000/orbit | 0.0 m | 54,866.0 m | 59.308 | 3,966 µs |
| 10 orbits | **IAM** | 548,517.7 m | **1.272 m** | 0.001427 | 224.1 µs |
| | SGP4-class | 548,518.2 m | 0.000 m | 0.000000 | 18.0 µs |
| | Cowell | 0.0 m | 548,518.2 m | 592.924 | 39,227 µs |
| 100 orbits | **IAM** | 5,345,388.4 m | **1.659 m** | 0.002609 | 226.9 µs |
| | SGP4-class | 5,345,387.9 m | 0.000 m | 0.000000 | 17.5 µs |
| | Cowell | 0.7 m | 5,345,388.6 m | 5773.367 | 382,001 µs |

**THE DECOMPOSITION IS THE RESULT.** IAM and SGP4-class agree against physical truth to **0.5 m
out of 5,345 km**. That agreement *proves* the 5,345 km is the **shared secular-only J2 model**,
not a lattice property. The lattice's own contribution is the MODEL column: **0.543 m at one
orbit, 1.659 m at a hundred.**

### It does not accumulate — measured across EVERY revolution 1..100

⛔ Neither a single sample nor two endpoints can answer "does it grow": quantisation error is a
fresh draw per epoch, the spread *within* one width is 2.3×, and my first two attempts at this
test were both unable to distinguish a slope from that noise. **The verdict is the SLOPE** of
rev-maximum against revolution number, over 12 epochs × 100 revolutions:

| K | max over 100 revs | min | slope (m/rev) | growth over 100 revs | rev-means first 10 → last 10 |
|---|---|---|---|---|---|
| 24 | 205.386 m | 87.929 | **+1.201e-02** | +1.20 m vs a 205 m spread | 77.294 → 78.515 |
| 32 | 4.177 m | 1.789 | **−2.743e-04** | −0.027 m vs a 4.18 m spread | 1.691 → 1.699 |
| 36 | 0.576 m | 0.267 | **−4.042e-05** | −0.004 m vs a 0.576 m spread | 0.2235 → 0.2448 |

**Every slope is negligible against the spread and two of three are negative.** Positive control
on the same axis: Cowell vs TRUTH grows 0.0016 → 0.0215 → 0.7262 m.

**Accuracy is a width choice, not a step-size tradeoff** — the tick is a permutation, not an
integration. **25-bit limbs give 0.58 m worst case.**

**Timing: IAM is flat with span** (258.9 µs at 1 orbit, 226.9 at 100); Cowell is linear, **96×**
over the same range. SGP4-class is also flat and 12× faster *in Python*, because IAM's row does
the four-tap solve and four ladder snaps in interpreted code — work that is wires in hardware.
**All wall times are host Python and compare only to each other.**

---

## ⛔⛔ WHAT IS *NOT* ESTABLISHED — read before quoting anything above

* ⛔⛔ **THERE IS NO MEASUREMENT OF THE LATTICE AS A PROPAGATOR.** `iam()` and `sgp4ish()` call
  the same `secular()` and `kep2cart()`; the tick never advances state. An integer-tick/carry
  path reproduces the float phase to 0.000000 m, which verifies the **carry mechanism** but is
  the same orbit model. **This is the top of the list.**
* ⛔ **The TRUTH reference's own error at 100 orbits is ~0.1 m** and was unmeasured when first
  published — convergence had been demonstrated at 1 orbit and used at 100, ten times coarser
  per orbit than where it was validated.
* ⛔ **An unexplained J2-order gap is open and deliberately left visible.** The 54.9 km is a pure
  mean-motion rate error (one scalar removes 99.89%), but the Brouwer mean-vs-osculating
  correction is **8× too small** to explain it. `guidance/tg_audit.py` carries this as a standing
  labelled FAIL rather than a guess.
* **The four-tap readout is not in RTL.** The sibling repo's `manip216_top.sv` wires **one**
  belt node; position is a simultaneous cross-section of all four banks, so it currently reads
  1 of 4. The build is three literal wires plus the `[1,−φ,1,−1]` tree.
* **Above K≈36 the measured error worsens** (0.578 m → 6.524 m at K=44). That is a **host floor,
  not the ladder**: limbs reach 31 bits and `a + b·φ` evaluated as a double has ulp ≈2.4e-7 =
  1.7 m at 7,000 km. Hardware keeps limbs integral and has no such floor — **but it has not been
  measured past it.**
* **To beat SGP4-class on accuracy you need short-period terms, and they are not implemented.**
  Today the engine **matches** SGP4-class and adds a bounded ~1 m. Short-period J2,
  density-varying drag, moving third body, SRP with eclipse: all state-dependent, none built.
* **`orbit_engine` holds state in 1,281 fabric flip-flops** with no generated reference arm.
  `arch/rtl/residual_taps.sv` already states the correct form: *"the down arm need not be
  stored… the base is GENERATED… **One state, not two.**"* **Unaddressed.**
* **`0 DSP` is not a nativity test.** `finder72` is 0 DSP *and* 42,437 LUT with the multiplier
  inlined. `orbit_engine` passes the real check — RTL components are Adders, Registers and Muxes
  with no multipliers — but it passes **on that evidence, not on the DSP count.**
* **Nothing is on silicon.** No bitstream, no board power, no ops/J for any guidance RTL.
* `guidance/tg_statevector_compare.py` is **RETRACTED in its own header and kept**: its IAM row
  and SGP4 row were the same code, which is why they agreed to the millimetre.

---

## LAYOUT

```
guidance/   the measurement scripts and dated write-ups 00..08
            tg_belt_readout.py    the belt tap, rank, and the exact Z[phi] certificate
            tg_belt_compare.py    IAM vs SGP4-class vs Cowell, two references
            tg_statevector_compare.py   ⛔ RETRACTED, kept
rtl/        orbit_engine.sv (generated) · perturb_unit.sv · force_class.vh
            tb_orbit.sv · tb_full_orbit.sv · tb_force.sv · tb_perturb.sv
            fib_lane_shift.sv · golden_mul_cp.sv   (dependencies, copied with provenance)
scripts/    route_guidance.tcl · route_guidance.sh   place-and-route with the gates
analysis/   exact_vs_float_gn_solve.py · golden_cg_width_growth.py
results/    raw synth, route and sim logs, dated
```
