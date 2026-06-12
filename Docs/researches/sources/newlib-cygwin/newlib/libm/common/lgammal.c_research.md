# Research: sources/newlib-cygwin/newlib/libm/common/lgammal.c

## Purpose
`lgammal.c` supplies the long-double log-gamma function on double-equivalent long-double targets.

## Important APIs/Data Structures
The public API is `long double lgammal(long double x)`. It delegates to `lgamma`.

## Control Flow
Under `_LDBL_EQ_DBL`, the function returns `lgamma(x)`. No implementation is emitted otherwise.

## Dependencies
Dependencies are `<math.h>`, `local.h`, `_LDBL_EQ_DBL`, and `lgamma`.

## Integration Points
It is listed in the common long-double source list and supplies public gamma-family coverage for same-format targets.

## Risks
Pole handling, `signgam` side effects if applicable, errno, and NaN behavior are inherited from `lgamma`. Wider long-double targets need a different implementation.

## Test/Build Signals
Tests should cover positive values, negative nonintegers, poles at non-positive integers, infinities, NaNs, errno behavior, and comparison with `lgamma`.
