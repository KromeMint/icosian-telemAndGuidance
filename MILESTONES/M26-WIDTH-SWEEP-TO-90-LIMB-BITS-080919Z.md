# M26: the 28-bit "near-linear" error was MY DOUBLE. Swept to 90 limb bits, 1.06e-20 m.

> From commit `8c093eb`, written `080919Z`.

```
CO 081000Z: "Our error is at 28 bits is almost linear. And why are we only going to
40K and 28 limb bits?"  BECAUSE MY HOST DOUBLE DIED THERE. There was no other reason.

THE FLOOR, PROVEN BY ARITHMETIC BEFORE THE RERUN: a + b*phi is a near-total
cancellation of two large integers, so a double's ABSOLUTE error scales with the
LIMB MAGNITUDE, not the value -- max|limb| * 2^-53. Against 7,000 km:
    K=40 -> 0.2011 m   K=48 -> 4.63 m   K=56 -> 655 m   K=64 -> 21,500 m
and the previously MEASURED tick-epoch error at K=40 was 0.165 m. Same number.
⇒ EVERY EXTRA LIMB BIT HELPS THE LATTICE AND HURTS THE DOUBLE AT THE SAME RATE,
  which is exactly why the gain per bit decayed from 1.0 to 0.5. Not saturation of
  the method. And it was about to REVERSE.

RERUN AT 80 DIGITS (mpmath), limbs kept as Python ints, K swept 16..128:
   K  bits |      rev1 max dr (m)     rev100 | bits of accuracy | per limb bit
  16    13 |        3.241690e+03  identical  |            11.08 |        0.852
  24    18 |        6.237166e+01  identical  |            16.78 |        0.932
  32    24 |        1.316283e+00  identical  |            22.34 |        0.931
  40    29 |        3.118362e-02  identical  |            27.74 |        0.957
  48    35 |        6.266244e-04  identical  |            33.38 |        0.954
  56    40 |        1.350591e-05  identical  |            38.91 |        0.973
  64    46 |        2.752158e-07  identical  |            44.53 |        0.968
  80    57 |        1.169144e-10  identical  |            55.73 |        0.978
  96    68 |        6.328112e-14  identical  |            66.58 |        0.979
 112    79 |        2.421237e-17  identical  |            77.94 |        0.987
 128    90 |        1.056302e-20  identical  |            89.10 |        0.990

⇒⇒ IT DOES NOT SATURATE. The ratio CLIMBS toward 1.0 (0.852 -> 0.990): one bit of
   accuracy per limb bit, all the way out. ZERO ACCUMULATION at every width -- rev 1
   and rev 100 agree to every printed digit, at all eleven widths.
⇒ Even at K=40 the double was costing 5x: 0.165 m vs 3.118e-2 m.

THE ENGINEERING READ: 35 limb bits buys sub-millimetre, 46 bits buys sub-micron, and
neither drifts over 100 revolutions. WIDTH IS THE ONLY DIAL.

⛔ NOT CLAIMED: this is a HOST measurement at 80 digits. Hardware keeps the limbs as
integers and never forms a + b*phi at all, so it has no such floor -- but THE INTEGER
DATAPATH IS NOT BUILT and its width cost is NOT MEASURED. Short-period perturbations
remain absent, so this MATCHES a secular model to these figures and does not beat one.
No synth, no route, no silicon.

Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>

```
