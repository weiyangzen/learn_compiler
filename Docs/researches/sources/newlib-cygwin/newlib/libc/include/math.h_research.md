# Research: sources/newlib-cygwin/newlib/libc/include/math.h

## Purpose
This public math header declares C/POSIX/Newlib math functions, floating-point classification macros, constants, and `float_t`/`double_t` type selection.

## Important APIs/data structures
It defines `HUGE_VAL`, `HUGE_VALF`, `HUGE_VALL`, `INFINITY`, `NAN`, `FP_*` categories, `math_errhandling`, classification macros such as `fpclassify`, `isfinite`, `isinf`, `isnan`, and comparison macros. It declares double, float, and long-double families for trig, hyperbolic, exponential, logarithmic, power, rounding, remainder, gamma, Bessel, and error functions.

## Control flow
The header chooses `float_t` and `double_t` from compiler evaluation method macros or target-provided `__FLOAT_TYPE` and `__DOUBLE_TYPE`. Classification macros prefer compiler builtins when available and fall back to helper functions. Feature macros gate XSI, BSD, ISO C99, and Newlib-specific declarations. It includes `machine/fastmath.h` near the end for target redirection.

## Dependencies
It includes `<sys/reent.h>`, `<sys/cdefs.h>`, `<machine/ieeefp.h>`, and `"_ansi.h"`, then conditionally `<machine/fastmath.h>`.

## Integration points
Math implementations must match the prototypes and error-handling choices. `machine/ieeefp.h` controls target floating-point behavior, and reentrant helper declarations integrate with `struct _reent`.

## Risks
Incorrect feature gating can expose symbols not implemented for a target. Floating-point classification has compiler- and representation-specific behavior, especially on targets with `_DOUBLE_IS_32BITS`, no infinities, or obsolete math enabled.

## Test/build signals
Builds should compile math users under multiple language standards and feature macro sets. Runtime tests should cover NaN, infinity, denormal, errno/fenv behavior, and float/double/long-double variants.
