# Research: sources/newlib-cygwin/newlib/libm/common/fmodl.c

## Purpose
`fmodl.c` implements the same-format long-double wrapper for floating remainder.

## Important APIs/Data Structures
The public API is `long double fmodl(long double x, long double y)`. It delegates to `fmod(x, y)`.

## Control Flow
Under `_LDBL_EQ_DBL`, the wrapper returns the double `fmod` result. Otherwise this file does not define `fmodl`.

## Dependencies
The file depends on `<math.h>`, `local.h`, `_LDBL_EQ_DBL`, and `fmod`.

## Integration Points
It is listed in `%C%_lsrc` and supplies the public long-double remainder API for same-format ABIs.

## Risks
Division-by-zero domain handling, NaNs, and signed-zero behavior are inherited from `fmod`. Wider long-double targets require a separate implementation.

## Test/Build Signals
Tests should cover positive and negative dividends/divisors, zero divisor, infinite operands, NaNs, signed zeros, and comparison with `fmod`.
