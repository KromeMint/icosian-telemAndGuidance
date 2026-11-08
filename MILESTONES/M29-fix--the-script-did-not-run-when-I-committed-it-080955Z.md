# M29 fix: the script did not run when I committed it

> From commit `790e3af`, written `080955Z`.

```
My edit cut the middle of a triple-quoted print and left it unterminated --
SyntaxError at line 145. I COMMITTED AND PUSHED BEFORE CHECKING THE EXIT CODE;
the rc=1 was in the output and I read past it. The analysis in M29 stands (it came
from the run before the edit) but the committed file did not execute.

Also corrected the table labels: they said "nesting^k", which implies exponential
growth, when ORDER = 5*NP is LINEAR in plate count. The rows now say how many PLATES
each phase count would need -- the 50M-phase row is ~10 million plates -- so they
cannot be quoted as achievable.

Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>

```
