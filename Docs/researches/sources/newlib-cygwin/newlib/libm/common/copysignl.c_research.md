# Research: sources/newlib-cygwin/newlib/libm/common/copysignl.c

## Purpose
`copysignl.c` implements the long-double `copysignl` symbol for double-equivalent long-double targets.

## Important APIs/Data Structures
The public API is `long double copysignl(long double x, long double y)`. It delegates to `copysign(x, y)` under `_LDBL_EQ_DBL`.

## Control Flow
The function copies the sign using the double implementation and returns the result. No code is emitted for true wider long-double formats.

## Dependencies
Dependencies are `<math.h>`, `local.h`, `_LDBL_EQ_DBL`, and `copysign`.

## Integration Points
It participates in common long-double source builds and provides sign manipulation for same-format ABIs.

## Risks
Correctness depends on sign-bit preservation for zeros and NaNs in the double implementation. Wrong guard configuration can create duplicate definitions.

## Test/Build Signals
Tests should cover positive/negative zeros, finite values, infinities, NaNs, and all sign combinations compared with `copysign`.
