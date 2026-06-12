# Research: sources/newlib-cygwin/newlib/libm/math/ef_tgamma.c

## Purpose
Implements the float IEEE-754 core for gamma function as `__ieee754_tgammaf`. This layer returns fdlibm numerical results and special values directly; public wrappers decide how to set `errno` or apply legacy libm policy.

## Important APIs/Data Structures
- Exports/defines: `__ieee754_tgammaf`.

## Control Flow
The function classifies arguments with fdlibm word macros, handles NaN/Inf/zero/domain boundaries, normalizes or reduces inputs as needed, then evaluates a polynomial/rational approximation or recurrence for the core gamma function result. Gamma-related paths carry sign information separately and switch formulas by argument range, reflection, and overflow thresholds.

## Dependencies
- Includes `fdlibm.h`.
- References fdlibm/internal symbols: `__ieee754_expf`, `__ieee754_lgammaf_r`, `__ieee754_tgammaf`.
- Notable helper calls in this file include `__ieee754_expf`.

## Integration Points
- Called by wrappers in `w_*.c`/`wf_*.c` and by other elementary functions that need a raw IEEE result.
- Shares coefficient tables and word-layout macros from `fdlibm.h` with the rest of newlib libm.

## Risks
- Overflow/underflow thresholds are part of the ABI-visible behavior and should not be adjusted casually.

## Test/Build Signals
- Build signal: this file should compile as part of the newlib libm archive with `fdlibm.h` visible and the configured precision guards set correctly.
- Runtime checks should include zeros, signed zeros, subnormals, infinities, NaNs, and representative accuracy points for the function family.
