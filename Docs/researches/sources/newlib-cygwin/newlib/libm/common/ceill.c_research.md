# Research: sources/newlib-cygwin/newlib/libm/common/ceill.c

## Purpose
`ceill.c` supplies `ceill` on platforms where `long double` has double precision.

## Important APIs/Data Structures
The public API is `long double ceill(long double x)`. It delegates to `ceil`.

## Control Flow
With `_LDBL_EQ_DBL`, the wrapper calls `ceil(x)` and returns the result. Without that macro, this file contributes no code.

## Dependencies
The file includes `<math.h>` and `local.h`, and depends on `_LDBL_EQ_DBL` and the double rounding function `ceil`.

## Integration Points
This source appears in `%C%_lsrc`, providing same-format long-double rounding support.

## Risks
Signed zero, infinities, NaNs, and current rounding-mode independence are inherited from `ceil`. The cast is safe only where `long double` and `double` share representation expectations.

## Test/Build Signals
Tests should cover fractional positives/negatives, integers, signed zero, infinities, NaNs, and parity with `ceil`.
