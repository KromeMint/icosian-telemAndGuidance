# M27: Jip was right, and the off-epoch "ceiling" was a THIRD bug, not a limit

> From commit `f770bf3`, written `080931Z`.

```
CO relayed Jip: "Agreement with the reference orbital model AT SAMPLED TICK EPOCHS
-- not independently measured physical positioning accuracy... It's not really the
10^-20 meters. It's that the accuracy keeps improving as you increase limb width,
with nearly one useful bit of accuracy per additional limb bit, rather than hitting
a numerical precision wall."
BOTH POINTS STAND. The second one is the result; the first one is the caveat I
should have led with and did not.

⛔⛔ AND HIS "AT SAMPLED TICK EPOCHS" POINTED STRAIGHT AT SOMETHING I HAD
UNDER-REPORTED: 1.06e-20 m is a TICK-EPOCH number. Between ticks, same width, the
error was ~725 m. A 22-order gap I had never swept.

THE PREMISE I HAD WRONG: I predicted the mid-tick error was CUBIC TRUNCATION and
therefore a hard ceiling that width could not buy past. Measured:
  * more LANES did NOTHING: at 240 anchors L=4 gave 60.96970 m, L=8 gave 60.96914 m
  * the error scaled as EXACTLY 1/anchors: 725 -> 246 -> 122 -> 61
NO INTERPOLATOR OF ANY ORDER BEHAVES THAT WAY. A STALE TERM DOES.
⇒ I interpolated the in-plane anchors and then FROZE the secular rotation at the
  INTEGER tick, so RAAN/argp were stale by up to DT/2:
      dRdt * DT/2 * r = 9.03e-7 * 97.1 * 7e6 = 613 m   -- the measured 725 m.
  THIRD real bug this propagator test has found, after the n0 tick interval and the
  epoch index off-by-one. All three were invisible to the old shared-function
  comparison by construction.

AFTER THE FIX, ORDER WORKS EXACTLY AS THEORY SAYS:
   anchors |     L=4           L=6           L=8
        30 |  5.270e+02    4.128e+00    3.958e-02
        60 |  3.304e+01    6.488e-02    1.563e-04
       120 |  2.067e+00    1.015e-03    6.121e-07
       240 |  1.292e-01    1.587e-05    2.393e-09
 ratios per anchor-doubling: L=4 -> 16,16,16 (h^4) · L=6 -> 64,64,64 (h^6)
                             L=8 -> 253,255,256 (h^8)
⇒⇒ THE DIFFERENCE STACK AT L LANES CONVERGES AT ORDER L. Textbook. And LANES is
   ALREADY A PARAMETER of manip_stack, currently 4 -- not a mechanism to invent.

⇒⇒ THERE ARE TWO INDEPENDENT DIALS AND I HAD BEEN REPORTING ONLY ONE:
   WIDTH  -> tick-epoch accuracy. ~1 bit per limb bit, no saturation, no
             accumulation. 1.06e-20 m at 90 limb bits. OFF-EPOCH IT BUYS EXACTLY
             ZERO (flat to six figures from K=40 to K=128).
   LANES  -> off-epoch accuracy, order L. 4 -> 8 lanes at the SAME 30 anchors buys
             527 m -> 0.0396 m, a factor of 13,300, for four more lanes of a
             3-add-per-lane stack. 240 anchors at L=8 reaches 2.4 NANOMETRES.
   ⇒ Jip's "choose an appropriate precision budget for your application without
     paying for unnecessary floating-point arithmetic" is right AND there are two
     budgets, not one. The cheap one is lanes.

⛔ WHAT IS STILL NOT DEMONSTRATED, and Jip states it correctly: this is agreement
with a SECULAR REFERENCE MODEL, not physical positioning accuracy. Real gravitational
field uncertainty, drag, initial-condition error and measurement would all swamp
these figures. Short-period perturbations remain absent. The K=128 datapath has not
been synthesised -- and neither has L=8. No route, no silicon.
⛔ My tolerances were wrong twice in this run (K>=32 vs K>=40 for the flatness gate),
and "hard ceiling" was the wrong word for what turned out to be a different dial.

Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>

```
