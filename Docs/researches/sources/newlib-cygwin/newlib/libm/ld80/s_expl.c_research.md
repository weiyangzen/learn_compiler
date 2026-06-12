# Research: sources/newlib-cygwin/newlib/libm/ld80/s_expl.c

## Purpose
Implements `expl(long double)` and `expm1l(long double)` for Intel 80-bit long double using Tang-style table-driven argument reduction.

## Important APIs/Data Structures
Exports `expl` and `expm1l`. Important structures include `union IEEEl2bits`, threshold constants `o_threshold` and `u_threshold`, small-argument polynomial coefficients `B3` through `B12`, and the `k_expl.h` interval tables/helpers.

## Control Flow
`expl` filters exceptional inputs, delegates range reduction to `__k_expl`, combines high/low significand pieces, and scales by `2**k`. `expm1l` uses a cancellation-safe polynomial near zero and otherwise reduces by interval endpoints before reconstructing `exp(x)-1` with separate positive and negative paths.

## Dependencies
Depends on `<sys/cdefs.h>`, `<float.h>`, `<ieeefp.h>`, `"../ld/fpmath.h"`, `"math.h"`, `"../ld/math_private.h"`, `"k_expl.h"`. It relies on `k_expl.h`, `SET_LDBL_EXPSIGN`, `ENTERI`, and `RETURN*` macros for precision and exception handling.

## Integration Points
Provides public long-double exponential symbols and shares the ld80 exponential kernel/table contract with other long-double math code.

## Risks
Cancellation in `expm1l`, overflow thresholds, compiler constant folding, and denormal scaling are fragile. The file assumes the `k_expl.h` reduction contract remains unchanged.

## Test/Build Signals
Build signal is successful compilation with `k_expl.h`. Tests should target tiny inputs, near-zero cancellation, positive overflow, negative saturation to `-1` for `expm1l`, NaNs, infinities, and interval boundaries.
