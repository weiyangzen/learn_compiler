# Research: sources/newlib-cygwin/newlib/libm/common/coshl.c

## Purpose
`coshl.c` supplies the hyperbolic cosine long-double symbol on targets where `long double` equals `double`.

## Important APIs/Data Structures
The public API is `long double coshl(long double x)`. It delegates to `cosh` under `_LDBL_EQ_DBL`.

## Control Flow
The wrapper returns `cosh(x)` directly. It is inactive for distinct long-double formats.

## Dependencies
The file depends on `<math.h>`, `local.h`, `_LDBL_EQ_DBL`, and `cosh`.

## Integration Points
It is included from `%C%_lsrc` and supplies the public same-format `coshl` API.

## Risks
Overflow thresholds and errno behavior are inherited from `cosh`. A target with wider long double must provide an implementation elsewhere.

## Test/Build Signals
Tests should cover small values, large overflow cases, infinities, NaNs, and comparison against `cosh`.
