# Research: sources/newlib-cygwin/newlib/libm/mathfp/e_atanh.c

## Purpose
Implements the double IEEE-754 core for inverse hyperbolic tangent as `__ieee754_atanh`. This layer returns fdlibm numerical results and special values directly; public wrappers decide how to set `errno` or apply legacy libm policy.

## Important APIs/Data Structures
- Exports/defines: `__ieee754_atanh`.
- Important local tables/constants include `one`, `zero`.
- Uses fdlibm representation macros to manipulate IEEE-754 words rather than C library classification alone.
- `_DOUBLE_IS_32BITS` guards prevent duplicate double wrappers when `double` is configured as 32-bit.

## Control Flow
The function classifies arguments with fdlibm word macros, handles NaN/Inf/zero/domain boundaries, normalizes or reduces inputs as needed, then evaluates a polynomial/rational approximation or recurrence for the core inverse hyperbolic tangent result.

## Dependencies
- Includes `fdlibm.h`.
- References fdlibm/internal symbols: `_DOUBLE_IS_32BITS`.
- Uses bit/error macros or constants: `EDOM`, `EXTRACT_WORDS`, `SET_HIGH_WORD`, `errno`.
- Notable helper calls in this file include `log`.

## Integration Points
- Called by wrappers in `w_*.c`/`wf_*.c` and by other elementary functions that need a raw IEEE result.
- Shares coefficient tables and word-layout macros from `fdlibm.h` with the rest of newlib libm.

## Risks
- Bit-word manipulation is sensitive to IEEE layout assumptions and must preserve signed zero, NaN payload behavior, subnormals, and infinities.
- Domain boundary handling is externally visible through NaN/Inf results and wrapper `errno` behavior.

## Test/Build Signals
- Build signal: this file should compile as part of the newlib libm archive with `fdlibm.h` visible and the configured precision guards set correctly.
- Runtime checks should include zeros, signed zeros, subnormals, infinities, NaNs, and representative accuracy points for the function family.
