# M25: a propagator advanced by the TICK -- and it found two real bugs immediately

> Written at `080912Z` from commit `4db8506`. See ../DTG-CORRECTIONS.md.

```
Closes the item M22 named TOP OF THE LIST: "a propagator whose state is advanced
by the TICK, not by kep2cart. Until that exists there is no measurement of the
lattice AS A PROPAGATOR -- only of its readout."

THE DESIGN: 30 ticks = one revolution of MEAN anomaly, which is the right clock
because M advances UNIFORMLY in time. At 30 fixed phases r/a and the in-plane
direction are CONSTANTS -- 30 literals -- so Kepler's equation needs NO Newton
iteration at runtime; the transcendental part is paid once, offline. Between ticks
the DIFFERENCE STACK interpolates: a cubic through four anchors, 3 adds, the same
(W,dW,d2W,d3W) advance manip_stack implements. Secular drift is integer carry
accumulators. NO kep2cart, NO Newton, NO shared helper with the reference --
verified by grepping the CODE (docstrings stripped; the first version of that check
failed on its own disclaimer, which contained the word it was grepping for).

⛔⛔ IT FOUND TWO REAL BUGS THE OLD COMPARISON STRUCTURALLY COULD NOT:
 1. THE TICK INTERVAL USED n0, NOT THE SECULARLY CORRECTED MEAN MOTION. Error was
    +4,668 m PER REVOLUTION, independent of limb width (4484 m at K=24, 4513 at
    K=40) and unhelped by denser anchors -- so not quantisation, not interpolation.
    The arithmetic pinned it: dn/n0 = 1.0616e-4, so a*2pi*dn/n0 = 7000 km * 2pi *
    1.0616e-4 = 4.67 km/rev, matching to three figures. THE TICK CLOCK MUST BE THE
    MEAN MOTION IT IS CLOCKING: dt = 2pi/(NT * n_corrected).
 2. AN EPOCH INDEX OFF-BY-ONE. floor(t/dt) returned u = 1.000 at a tick epoch with
    k short by one, so the SECULAR ACCUMULATORS were short exactly one tick:
    f*cos(i)*dt = 1.754e-4 rad of RAAN = 1.2 km CROSS-TRACK. Measured d(RAAN) was
    -1.754e-4, matching to four figures.
    ⛔ MY FIRST GUESS WAS WRONG AND THE DECOMPOSITION SAID SO: I wrote that float
      division was losing the low bits of the PHASE. dM measured +1.1e-13 rad ->
      0.0000 m along-track. The phase was exact; the error was cross-track and it
      was an INDEX error. Fixed by ROUNDING not flooring, which also centres the
      cubic on its four anchors instead of running to the edge.

RESULTS -- AT EXACT TICK EPOCHS, ALL 30 PHASES SAMPLED (no stride):
   K  bits | rev 1 max dr | rev 100 max dr |  slope m/rev | max dv (m/s)
  16    11 |   3241.690454 |    3241.690455 |     +9.9e-09 |   2.178481
  24    17 |     62.371624 |      62.371635 |     +1.1e-07 |   0.047479
  32    22 |      1.316657 |       1.316674 |     +1.7e-07 |   0.001004
  40    28 |      0.164974 |       0.164978 |     +4.0e-08 |   0.000294
 ⇒ ZERO ACCUMULATION. rev 1 and rev 100 agree to five or six significant figures;
   the slope is ~1e-7 m/rev. The error is PURE WIDTH -- there is no secular term,
   because the phase is an integer and integers do not drift.
 ⛔ The slope was first computed on range(0,NT,6) -- 5 of 30 phases. A SUBSAMPLE
   CANNOT BOUND A MAXIMUM, and a 6.67% stride once made me report then retract a
   clean fmax. All 30 phases now, and the gate requires the rev-100 BAND to be flat
   too, not just the slope.

BETWEEN TICKS, and ⛔ P2 WAS WRONG AS PREDICTED:
  u=0 -> 0.165 m · 0.125 -> 178.9 · 0.25 -> 336.3 · 0.5 -> 721.3 · 0.75 -> 387.1
  anchors 30 -> 721.3 m · 60 -> 245.8 · 240 -> 61.0 · 1920 -> 7.6
 I predicted 4th-power scaling. It is roughly LINEAR in anchor count (2.9x/4.0x/8.0x
 for 2x/4x/8x). WHY, and it is a real tradeoff: denser anchors cut cubic TRUNCATION
 as h^4, but the third difference d3 AMPLIFIES the Z[phi] snap noise of the anchors
 (~8x) and that term does not shrink with density. There is an OPTIMUM anchor density
 per limb width and I HAVE NOT LOCATED IT. NOT MEASURED.

HEAD TO HEAD, same epochs, same dynamics:
       span          propagator       |dr| (m)    |dv| (m/s)      wall
    1 orbit     TICK propagator       4.853652      0.003819    11.0us
                Cowell RK4 1000/orb  54865.997719  59.308391  4051.7us
   10 orbit     TICK propagator      47.278646      0.038733    10.0us
                Cowell RK4 1000/orb 548518.200603 592.923617 39784.6us
  100 orbit     TICK propagator     389.605627      0.332857     9.8us
                Cowell RK4 1000/orb 5345388.587004 5773.366797 388922.5us
 ⛔⛔ DO NOT READ THE COWELL COLUMN AS AN ACCURACY COMPARISON. Cowell integrates FULL
   J2; the reference is SECULAR-ONLY. That column is a MODEL DIFFERENCE, the same
   thing that made me withdraw M21's "vs TRUTH" column. Reading it as "we beat Cowell
   by 10,000x" would be repeating that exact error.
 ⚑ WHAT THE TABLE DOES SHOW HONESTLY: the TICK propagator's wall time is FLAT with
   span -- 11.0 us at one orbit, 9.8 us at a hundred -- against Cowell's linear
   4.1 ms -> 389 ms, 97x over the same range. O(1) vs O(N) in span. Host Python both.
 ⛔ The 1-orbit TICK row reads 4.85 m, not 0.165 m, because T = norb*2pi/n0 is NOT a
   tick epoch under the corrected mean motion -- it lands mid-tick, so that row carries
   the cubic error. Consistent with the mid-tick table, and stated rather than smoothed.
 ⛔ THE SGP4-CLASS ROW IS DELIBERATELY ABSENT: it implements the SAME secular model as
   the reference, so it is identically zero by construction and would be one propagator
   reported twice -- precisely the defect M22 found.

NOT CLAIMED: no synthesis, no route, no silicon for this propagator. The anchors are
host floats snapped to Z[phi]; the integer-limb hardware path is not built. Short-period
perturbations remain absent, so this matches a secular model and does not beat one.

Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>

```
