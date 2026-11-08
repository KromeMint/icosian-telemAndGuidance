# M30: first PHYSICAL test. The 55 km decomposes 96.3% initialisation / 1,255 m short-period.

> From commit `bd308ea`, written `080955Z`.

```
CO 081115Z: "double check it is native, then press on." Native audit passed; this is
the press-on. Jip's correct criticism was that every orbit number so far compared to
an ANALYTIC SECULAR MODEL, not to physical dynamics. The reference here is a CONVERGED
RK4 INTEGRATION OF THE FULL J2 FIELD, convergence demonstrated (sub-mm over one orbit
at 64,000 steps). FIRST TIME THAT HAS BEEN DONE.

NATIVITY RE-AUDITED FIRST (tg_native_audit), criterion by criterion:
  no stored codebook · persistence is the tick · down arm free (120/120 on record)
  ⚑ NO INDEX -- C^k is reached by ITERATING the tick, not by a phase->value table. THAT
    IS THE CRITERION THE 30-ANCHOR FORM FAILED, and the pair form passes it.
  ⚑ the arms coincide POINTWISE at exactly k=0 and k=15 -- THE FOLD, C^15 = -I, showing
    up unasked. The pair degenerates at the antipode and nowhere else. Geometry, not
    indexing. (My first version of this test compared the arms as SETS and read 29 of
    29, which is trivially true for a cycle traversed both ways. Bad test, fixed.)
  ⚑ two fixed carrier nodes with Z[phi] weights reach their plane DENSELY: 0.029 arcsec
    at 26 limb bits = 0.98 m at 7,000 km, at 0.932 bits per limb bit -- THE SAME DIAL AS
    THE RADIUS. (K=40 reads worse than K=36, the host-double floor from M26 again.)
  ⚠ OPEN: A and B are PER-ORBIT constants. Elaboration literals for a fixed orbit,
    runtime values for a general engine, AND THAT COST IS NOT SYNTHESISED EITHER WAY.
    Also ⛔ 0 DSP is not a nativity test: A*up is a*x + b*(phi*x), free only if a,b are
    literals. Not synthesised.

THE PAIR PROPAGATOR AGAINST THE PHYSICAL FIELD:
    K   worst |dr| vs FULL J2      median
   16          56,476.051 m    30,151.038 m
   24          55,606.519 m    29,641.972 m
   32          55,589.136 m    29,632.730 m
   40          55,589.677 m    29,632.649 m
⇒ IT SATURATES BY K=32. Saturation with WIDTH is the signature of a MODEL gap, not a
  numerical one. The propagator is numerically exact; the physics is what is missing.
⇒ And 55.6 km here vs the 54.9 km M22 found and could not explain -- TWO INDEPENDENT
  MEASUREMENTS LANDING ON THE SAME GAP.

THE DECOMPOSITION, BY FITTING NOT BY FORMULA:
  ⛔ I did NOT use a Brouwer expansion. I tried that in M22 and it came out 8x too
    small. Instead I FIT the secular model's six elements to the integrated trajectory
    by least squares; whatever the BEST POSSIBLE secular fit cannot remove IS the
    short-period content, by definition.
    RMS with osculating ICs taken as mean    : 33,795.7 m
    RMS after fitting the best secular model :  1,255.1 m
    ⇒ 96.3% REMOVED WITH NO NEW PHYSICS. IT WAS MY INITIALISATION.
    fitted a = 6994.307318 km against 7000 started -> mean-a offset -5,692.7 m
    ⚑ and M22's Brouwer first-order attempt gave -743 m. Ratio 7.7 -- MATCHING THE
      "8x too small" MEASURED THEN. Two independent routes agreeing.
  ⇒⇒ THIS CLOSES THE M22 OPEN ITEM. The unexplained J2-order gap was osculating
     elements fed to a mean-element model, and it is now measured rather than guessed.

⇒⇒ THE IRREDUCIBLE SHORT-PERIOD CONTENT IS 1,255 m RMS. That is the honest size of
   the physics gap and it is what any short-period correction must buy back. Every
   prior milestone listed short-period as "absent" without ever sizing it.

⛔ NOT CLAIMED: no short-period correction is implemented. Nothing here is synthesised,
routed, or on silicon. The E-clock emits states at UNIFORM E which are NON-UNIFORM in
time; an arbitrary-t query needs bracketing ticks plus an amplitude adjustment, and that
asymmetry is real and stated, not hidden.

Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>

```
