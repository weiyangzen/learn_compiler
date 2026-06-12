# Research: sources/newlib-cygwin/newlib/libm/common/floorl.c

## Purpose
`floorl.c` supplies the long-double floor function for double-equivalent long-double targets.

## Important APIs/Data Structures
The public API is `long double floorl(long double x)`. It calls `floor` under `_LDBL_EQ_DBL`.

## Control Flow
The wrapper returns `floor(x)` directly. It is not active for wider long-double formats.

## Dependencies
Dependencies are `<math.h>`, `local.h`, `_LDBL_EQ_DBL`, and `floor`.

## Integration Points
It is included from the common long-double source list and supplies a public rounding API.

## Risks
Signed-zero and NaN behavior are inherited from `floor`. Incorrect build guards can create missing or duplicate `floorl` symbols.

## Test/Build Signals
Tests should cover fractional positive and negative values, integers, signed zeros, infinities, NaNs, and comparison with `floor`.
