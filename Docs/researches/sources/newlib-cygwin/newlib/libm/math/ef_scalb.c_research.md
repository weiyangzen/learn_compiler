# Research: sources/newlib-cygwin/newlib/libm/math/ef_scalb.c

## Purpose
Implements the float IEEE-754 core for radix scaling as `__ieee754_scalbf`. This layer returns fdlibm numerical results and special values directly; public wrappers decide how to set `errno` or apply legacy libm policy.

## Important APIs/Data Structures
- Exports/defines: `__ieee754_scalbf`.

## Control Flow
The function classifies arguments with fdlibm word macros, handles NaN/Inf/zero/domain boundaries, normalizes or reduces inputs as needed, then evaluates a polynomial/rational approximation or recurrence for the core radix scaling result.

## Dependencies
- Includes `fdlibm.h`, `limits.h`.
- References fdlibm/internal symbols: `__ieee754_scalbf`.
- Notable helper calls in this file include `scalbnf`.

## Integration Points
- Called by wrappers in `w_*.c`/`wf_*.c` and by other elementary functions that need a raw IEEE result.
- Shares coefficient tables and word-layout macros from `fdlibm.h` with the rest of newlib libm.

## Risks
- Main risk is preserving fdlibm compatibility for exceptional values and rounding-sensitive coefficients.

## Test/Build Signals
- Build signal: this file should compile as part of the newlib libm archive with `fdlibm.h` visible and the configured precision guards set correctly.
- Runtime checks should include zeros, signed zeros, subnormals, infinities, NaNs, and representative accuracy points for the function family.
