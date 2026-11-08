# M28: I was not being native. The orbit is the UP/DOWN PAIR, and that deletes my scaffolding.

> From commit `b7e1bb8`, written `080955Z`.

```
CO 081045Z: "are you approaching these issues natively or are you just trying to
solve them in ways that are familiar to conventional process?"

THE ANSWER IS CONVENTIONAL AND THE TESTS SAY SO FOUR WAYS.

THE TELLS, before any test:
 * my 30 anchors are an INDEX -- phase k -> (r, cos nu, sin nu), a name-to-place
   table. My own record says the datum is its own address and that an index was the
   category error behind 92.9% of a chip. I rebuilt one and called it a generator.
 * I call Newton's method. Offline, but the transcendental solve is still there --
   I moved it where it would not show up in the timing column.
 * I INTERPOLATE TRIG FUNCTIONS on a machine whose primitive IS rotation.
 * I use (a,e,i,RAAN,argp,M), a coordinate system built for a different machine,
   then pay to keep it in sync with the tick.
 * the difference stack used BACKWARDS: its content is next(x_k) = x_k + x_{k+1},
   it GENERATES a sequence from four numbers. I used it to smooth a table.
 * ⛔ AND THE BUG RECORD IS THE PROOF: all three bugs the tick propagator found were
   CLOCK-MISMATCH bugs -- tick interval vs mean motion, epoch index vs accumulator,
   interpolated anchors vs frozen rotation. NOT ONE WAS PHYSICS. That is an
   impedance mismatch between two time parameterisations, which is what you get
   bolting a tick onto a model that already has its own.

MEASURED:
 H1 PASS  A CIRCULAR ORBIT IS EXACTLY C^k. One fixed rotation applied k times
          reproduces the exact circular orbit to 9.45e-08 m over 10 revolutions,
          with closure exact by construction. ⇒ AT e=0 THE ENTIRE ANCHOR-AND-
          INTERPOLATION APPARATUS IS UNNECESSARY. I built scaffolding and then
          debugged the scaffolding three times.
 H2 PASS  KEPLER'S EQUATION IS A CONSEQUENCE OF CHOOSING M AS THE CLOCK. At e=0.3
          the spread of dE/dk is 65% of uniform and dnu/dk is 54.8% -- but clock E
          uniformly and r/a = 1 - e cos E is a PURE FUNCTION OF TICK PHASE with no
          solve anywhere. The non-uniformity moves entirely into TIME, which is the
          one axis the architecture already owns ("t mod 30 is the phase; the lag
          is the operand"). I CHOSE M. That is the only reason a Newton iteration,
          an equation of the centre, and a 30-anchor table exist in my build.
 H3 REFUTED AS STATED  eccentricity is NOT simply "the second SO(4) tick angle":
          an ellipse needs a COUNTER-ROTATING pair (+E and -E) and the measured tick
          angles are 204 and 84 degrees, neither equal nor opposite. Reported as
          refuted rather than massaged.
 H4 PASS  BUT THE REFUTATION POINTED THE RIGHT WAY. A Kepler ellipse IS a two-term
          epicycle: z = A e^(iE) + B e^(-iE) - e with A=(1+sqrt(1-e^2))/2,
          B=(1-sqrt(1-e^2))/2. Counter-rotating IS the UP/DOWN PAIR, and the down arm
          is FREE on record (g5bar q g6bar == C^-1, 120/120, same netlist with
          conjugated elaboration literals).
          MEASURED: the pair reproduces the Kepler ellipse to 2.5e-16 -- machine
          epsilon -- at EVERY eccentricity from 0 to 0.9, 2000 samples each.
          AND |z| = 1 - e cos E falls out: THE RADIUS IS IMPLIED BY THE PAIR, not
          stored. A+B=1 and A-B=sqrt(1-e^2), so ECCENTRICITY IS THE AMPLITUDE RATIO
          OF THE TWO ARMS plus a fixed offset -- not a parameter of the dynamics.
          The tick is the same tick on both arms.

⇒⇒ WHAT THE NATIVE FORM DELETES FROM WHAT I BUILT THIS WATCH: the 30-anchor table
   (an index), the cubic interpolation stack used as a smoother, the Newton solve in
   the generator, the equation of the centre, and the separate radial snap. Every one
   was scaffolding around the choice to clock MEAN anomaly.

⛔ NOT CLAIMED: this is the two-body conic only. Secular J2 still rotates the frame
and short-period J2 is still absent -- but in this form they become PERTURBATIONS OF
THE TWO AMPLITUDES AND THE OFFSET rather than corrections to a table. NOT MEASURED.
No synth, no route, no silicon for the pair form.

Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>

```
