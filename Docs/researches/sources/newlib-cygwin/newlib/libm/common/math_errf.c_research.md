# Research: sources/newlib-cygwin/newlib/libm/common/math_errf.c

## Purpose
`math_errf.c` implements single-precision special-case error helpers for newer libm algorithms.

## Important APIs/Data Structures
It defines hidden functions `__math_uflowf`, `__math_may_uflowf` when enabled for non-obsolete math, `__math_oflowf`, `__math_divzerof`, and `__math_invalidf`. Internal helpers are `with_errnof` and `xflowf`.

## Control Flow
The helpers create underflow or overflow by multiplying tiny or huge floats, divide by zero for divide-by-zero cases, and create invalid NaNs for domain errors. `errno` is set to `ERANGE` or `EDOM` only when `WANT_ERRNO` is enabled.

## Dependencies
Dependencies are `fdlibm.h`, `math_config.h`, and optionally `<errno.h>`. The code uses `isnan` and compile-time flags `WANT_ERRNO`, `WANT_ERRNO_UFLOW`, and `__OBSOLETE_MATH`.

## Integration Points
`cosf` and other single-precision common math routines call these helpers through declarations in `math_config.h`.

## Risks
The helper definitions are conditional, so caller configuration must match. The constants selected for `xflowf` determine whether underflow/overflow exceptions are raised reliably. Errno policy changes are externally observable.

## Test/Build Signals
Tests should cover `cosf(INFINITY)` invalid handling and float overflow/underflow helpers through public math functions. Build signals include successful link of all float routines requiring `__math_*f` symbols.
