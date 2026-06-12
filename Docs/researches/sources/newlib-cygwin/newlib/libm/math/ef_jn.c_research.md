# Research: sources/newlib-cygwin/newlib/libm/math/ef_jn.c

## Purpose
Implements the float IEEE-754 core for integer-order Bessel Jn/Yn as `__ieee754_jnf, __ieee754_ynf`. This layer returns fdlibm numerical results and special values directly; public wrappers decide how to set `errno` or apply legacy libm policy.

## Important APIs/Data Structures
- Exports/defines: `__ieee754_jnf`, `__ieee754_ynf`.
- Important local tables/constants include `zero`.
- Uses fdlibm representation macros to manipulate IEEE-754 words rather than C library classification alone.

## Control Flow
The function classifies arguments with fdlibm word macros, handles NaN/Inf/zero/domain boundaries, normalizes or reduces inputs as needed, then evaluates a polynomial/rational approximation or recurrence for the core integer-order Bessel Jn/Yn result. Bessel paths split between small-argument series, asymptotic large-argument forms, and recurrence for integer orders.

## Dependencies
- Includes `fdlibm.h`.
- References fdlibm/internal symbols: `__ieee754_j0f`, `__ieee754_j1f`, `__ieee754_jnf`, `__ieee754_logf`, `__ieee754_y0f`, `__ieee754_y1f`, `__ieee754_ynf`.
- Uses bit/error macros or constants: `FLT_UWORD_IS_INFINITE`, `FLT_UWORD_IS_NAN`, `FLT_UWORD_IS_ZERO`, `GET_FLOAT_WORD`.
- Notable helper calls in this file include `__ieee754_logf`, `log`.

## Integration Points
- Called by wrappers in `w_*.c`/`wf_*.c` and by other elementary functions that need a raw IEEE result.
- Shares coefficient tables and word-layout macros from `fdlibm.h` with the rest of newlib libm.

## Risks
- Bit-word manipulation is sensitive to IEEE layout assumptions and must preserve signed zero, NaN payload behavior, subnormals, and infinities.

## Test/Build Signals
- Build signal: this file should compile as part of the newlib libm archive with `fdlibm.h` visible and the configured precision guards set correctly.
- Runtime checks should include zeros, signed zeros, subnormals, infinities, NaNs, and representative accuracy points for the function family.
