# Research: sources/newlib-cygwin/newlib/libm/common/nearbyintl.c

## Purpose
`nearbyintl.c` supplies the long-double nearby-integer function for double-equivalent targets.

## Important APIs/Data Structures
The public API is `long double nearbyintl(long double x)`. It delegates to `nearbyint`.

## Control Flow
Under `_LDBL_EQ_DBL`, the wrapper returns `nearbyint(x)`. It does not emit code for wider long-double targets.

## Dependencies
The file depends on `<math.h>`, `local.h`, `_LDBL_EQ_DBL`, and `nearbyint`.

## Integration Points
It is in `%C%_lsrc` and supplies current-rounding-mode integer rounding without raising inexact in the public long-double API.

## Risks
Rounding behavior depends on the active rounding mode. Exception behavior is inherited from `nearbyint`, which is the key distinction from `rint`.

## Test/Build Signals
Tests should cover all rounding modes, halfway values, signed zeros, infinities, NaNs, and comparison with `nearbyint`.
