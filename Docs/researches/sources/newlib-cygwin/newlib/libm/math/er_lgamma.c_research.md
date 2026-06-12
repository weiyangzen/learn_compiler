# Research: sources/newlib-cygwin/newlib/libm/math/er_lgamma.c

## Purpose
Implements the double IEEE-754 core for log gamma as `__ieee754_lgamma_r`. This layer returns fdlibm numerical results and special values directly; public wrappers decide how to set `errno` or apply legacy libm policy.

## Important APIs/Data Structures
- Exports/defines: `__ieee754_lgamma_r`.
- Important local tables/constants include `zero`.
- Uses fdlibm representation macros to manipulate IEEE-754 words rather than C library classification alone.

## Control Flow
The function classifies arguments with fdlibm word macros, handles NaN/Inf/zero/domain boundaries, normalizes or reduces inputs as needed, then evaluates a polynomial/rational approximation or recurrence for the core log gamma result. Gamma-related paths carry sign information separately and switch formulas by argument range, reflection, and overflow thresholds.

## Dependencies
- Includes `fdlibm.h`.
- References fdlibm/internal symbols: `__ieee754_lgamma_r`, `__ieee754_log`, `__kernel_cos`, `__kernel_sin`.
- Uses bit/error macros or constants: `EXTRACT_WORDS`, `GET_HIGH_WORD`, `GET_LOW_WORD`.
- Notable helper calls in this file include `__ieee754_log`, `__kernel_sin`, `__kernel_cos`, `sin`, `log`.

## Integration Points
- Called by wrappers in `w_*.c`/`wf_*.c` and by other elementary functions that need a raw IEEE result.
- Shares coefficient tables and word-layout macros from `fdlibm.h` with the rest of newlib libm.

## Risks
- Bit-word manipulation is sensitive to IEEE layout assumptions and must preserve signed zero, NaN payload behavior, subnormals, and infinities.
- Overflow/underflow thresholds are part of the ABI-visible behavior and should not be adjusted casually.

## Test/Build Signals
- Build signal: this file should compile as part of the newlib libm archive with `fdlibm.h` visible and the configured precision guards set correctly.
- Runtime checks should include zeros, signed zeros, subnormals, infinities, NaNs, and representative accuracy points for the function family.
