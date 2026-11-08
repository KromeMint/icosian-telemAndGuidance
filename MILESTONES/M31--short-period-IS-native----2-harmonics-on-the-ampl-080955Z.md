# M31: short period IS native -- 2 harmonics on the amplitudes + 1 clock correction, 98.6%

> From commit `b8d04e0`, written `080955Z`.

```
M30 sized the gap at 1,255 m RMS of irreducible short-period content against a
converged full-J2 integration. This asks whether that content is native to the pair
form, and it is.

MEASURED, in the PAIR'S OWN PLANE (the frame A and B actually live in -- my three
earlier attempts all failed because I differenced positions in a ROTATING frame,
where a secular rate error smears across every harmonic):
   harmonics  linear term   in-plane RMS left   reduction
           0           no           787.595 m      50.15%
           2           no           129.738 m      91.79%
           2          yes            22.024 m      98.61%   <-
           3          yes            14.867 m      99.06%
           6          yes             6.836 m      99.57%

⇒⇒ SHORT PERIOD IS A MODULATION OF THE TWO AMPLITUDES PLUS A CLOCK CORRECTION. Not a
   correction table, not an index, not a per-step force evaluation. THE SAME TWO
   NUMBERS that encode ECCENTRICITY (M28) and place the DIRECTION between coarse
   phases (M29) also carry the SHORT-PERIOD content. One mechanism, three jobs.
⇒ AND THE SPLIT IS PHYSICALLY HONEST: the linear-in-E term is a MEAN-MOTION correction
  and belongs in the CLOCK; the harmonics belong in the AMPLITUDES. Putting the linear
  term where it belongs is what took 91.79% to 98.61%.

⛔ A FOURIER BASIS CANNOT ABSORB A RAMP, AND I TRIED. The first version of this
measurement PLATEAUED at ~87 m no matter how many harmonics were kept (91.79% at 2,
94.50% at 6), and the y-spectrum carried a 1/m tail (68, 56, 48, 41 at m=5..8) -- the
sawtooth signature I have now seen four times tonight. CAUSE WAS MINE: I hardcoded the
secular elements from M30's PRINTOUT at six figures, and M30's fit was a coarse
coordinate descent that stopped on step size rather than at an optimum. The leftover
was a residual secular RATE, which is not periodic and which no number of harmonics
can represent.

⛔ NOT CLAIMED, AND THIS IS THE REAL LIMIT: THIS IS A FIT. It demonstrates that the
FORM is sufficient -- that short period lives in the amplitudes and the clock -- NOT
that the coefficients are derivable from J2 in closed form natively. Deriving them
rather than fitting them is the next thing, and until that is done this is a
demonstration of sufficiency, not a method. Nothing here is synthesised, routed, or on
silicon, and the A/B amplitudes are still per-orbit constants whose runtime-vs-
elaboration cost is unmeasured.

Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>

```
