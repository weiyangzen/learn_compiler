# Research: sources/newlib-cygwin/winsup/cygwin/math/acosl.c

Purpose: Implements long-double arccosine for the runtime. On x86_64 it uses x87 instructions; when `long double` is the same size as `double`, it falls back to a C formula.

Important APIs/data structures: Exports `long double acosl(long double x)`. Uses `<math.h>`, x87 `fld`, `fmul`, `fld1`, `fsubp`, `fsqrt`, `fxch`, and `fpatan` on `__x86_64__`, or `atanl(sqrtl(1 - x*x) / x)` on double-sized long double targets.

Control flow: Initializes `res` to zero. Architecture conditionals select inline assembly or C fallback. The x87 path computes `sqrt(1 - x^2)` and then uses `fpatan` with `x` to derive arccosine.

Dependencies: Requires compiler support for GNU inline assembly on x86_64 and libm functions for the fallback.

Integration points: Provides the exported `acosl` symbol used by C math callers and other long-double math functions.

Risks: Domain handling and `errno` are delegated to FPU/libm behavior; the function does not explicitly check `|x| <= 1`. Inline assembly is architecture-specific and must maintain the x87 stack constraints correctly.

Test/build signals: Tests should cover values `-1`, `0`, `1`, out-of-domain inputs, NaN, signed zero effects, fallback-target builds, and comparison against reference libm accuracy.
