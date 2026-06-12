# Research: sources/newlib-cygwin/newlib/libm/math/ef_pow.c

## Purpose
Implements the float IEEE-754 core for power function as `__ieee754_powf`. This layer returns fdlibm numerical results and special values directly; public wrappers decide how to set `errno` or apply legacy libm policy.

## Important APIs/Data Structures
- Exports/defines: `__ieee754_powf`.
- Uses fdlibm representation macros to manipulate IEEE-754 words rather than C library classification alone.
- Some or all code is guarded by `__OBSOLETE_MATH`, so availability depends on the configured newlib math mode.

## Control Flow
The function classifies arguments with fdlibm word macros, handles NaN/Inf/zero/domain boundaries, normalizes or reduces inputs as needed, then evaluates a polynomial/rational approximation or recurrence for the core power function result.

## Dependencies
- Includes `fdlibm.h`, `math_config.h`.
- References fdlibm/internal symbols: `__OBSOLETE_MATH`, `__ieee754_powf`, `__ieee754_sqrtf`, `__math_oflowf`, `__math_uflowf`.
- Uses bit/error macros or constants: `FLT_UWORD_EXP_MAX`, `FLT_UWORD_EXP_MIN`, `FLT_UWORD_IS_INFINITE`, `FLT_UWORD_IS_NAN`, `FLT_UWORD_IS_SUBNORMAL`, `FLT_UWORD_IS_ZERO`, `GET_FLOAT_WORD`, `SET_FLOAT_WORD`.
- Notable helper calls in this file include `__ieee754_sqrtf`, `scalbnf`, `log`, `sqrt`.

## Integration Points
- Called by wrappers in `w_*.c`/`wf_*.c` and by other elementary functions that need a raw IEEE result.
- Shares coefficient tables and word-layout macros from `fdlibm.h` with the rest of newlib libm.

## Risks
- Bit-word manipulation is sensitive to IEEE layout assumptions and must preserve signed zero, NaN payload behavior, subnormals, and infinities.
- Overflow/underflow thresholds are part of the ABI-visible behavior and should not be adjusted casually.

## Test/Build Signals
- Build signal: this file should compile as part of the newlib libm archive with `fdlibm.h` visible and the configured precision guards set correctly.
- Runtime checks should include zeros, signed zeros, subnormals, infinities, NaNs, and representative accuracy points for the function family.
- Configuration coverage should include whether `__OBSOLETE_MATH` enables or excludes this implementation.
