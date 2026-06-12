# Research: sources/newlib-cygwin/newlib/libm/mathfp/e_j0.c

## Purpose
Implements the double IEEE-754 core for Bessel J0/Y0 as `j0, y0`. This layer returns fdlibm numerical results and special values directly; public wrappers decide how to set `errno` or apply legacy libm policy.

## Important APIs/Data Structures
- Exports/defines: `j0`, `y0`.
- Important local tables/constants include `pR2`, `pR3`, `pR5`, `pR8`, `pS2`, `pS3`, `pS5`, `pS8`, `pzero`, `qR2`, `qR3`, `qR5`, ....
- Uses fdlibm representation macros to manipulate IEEE-754 words rather than C library classification alone.
- `_DOUBLE_IS_32BITS` guards prevent duplicate double wrappers when `double` is configured as 32-bit.

## Control Flow
The function classifies arguments with fdlibm word macros, handles NaN/Inf/zero/domain boundaries, normalizes or reduces inputs as needed, then evaluates a polynomial/rational approximation or recurrence for the core Bessel J0/Y0 result. Bessel paths split between small-argument series, asymptotic large-argument forms, and recurrence for integer orders.

## Dependencies
- Includes `fdlibm.h`.
- References fdlibm/internal symbols: `_DOUBLE_IS_32BITS`.
- Uses bit/error macros or constants: `EXTRACT_WORDS`, `GET_HIGH_WORD`.
- Notable helper calls in this file include `sin`, `cos`, `log`, `sqrt`.

## Integration Points
- Called by wrappers in `w_*.c`/`wf_*.c` and by other elementary functions that need a raw IEEE result.
- Shares coefficient tables and word-layout macros from `fdlibm.h` with the rest of newlib libm.

## Risks
- Bit-word manipulation is sensitive to IEEE layout assumptions and must preserve signed zero, NaN payload behavior, subnormals, and infinities.

## Test/Build Signals
- Build signal: this file should compile as part of the newlib libm archive with `fdlibm.h` visible and the configured precision guards set correctly.
- Runtime checks should include zeros, signed zeros, subnormals, infinities, NaNs, and representative accuracy points for the function family.
