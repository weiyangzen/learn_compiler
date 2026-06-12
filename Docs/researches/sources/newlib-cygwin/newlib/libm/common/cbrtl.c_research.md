# Research: sources/newlib-cygwin/newlib/libm/common/cbrtl.c

## Purpose
`cbrtl.c` provides the long-double cube root API for targets where `long double` equals `double`.

## Important APIs/Data Structures
The public API is `long double cbrtl(long double x)`. It delegates to `cbrt` under `_LDBL_EQ_DBL`.

## Control Flow
The function returns `cbrt(x)` with no additional handling. The file emits no implementation for wider long-double formats.

## Dependencies
Dependencies are `<math.h>`, `local.h`, `_LDBL_EQ_DBL`, and the double `cbrt` symbol.

## Integration Points
`cbrtl` is listed in common long-double sources and supplies a public API shim in same-format configurations.

## Risks
All accuracy and exception behavior follows `cbrt`. Misconfiguration can lead to absent `cbrtl` on targets without an alternate implementation.

## Test/Build Signals
Tests should cover positive and negative inputs, zeros, subnormals, infinities, NaNs, and comparison against `cbrt`.
