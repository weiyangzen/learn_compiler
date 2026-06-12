# Research: sources/newlib-cygwin/newlib/libm/common/log1pl.c

## Purpose
`log1pl.c` supplies the cancellation-aware `log(1+x)` long-double API for double-equivalent targets.

## Important APIs/Data Structures
The public API is `long double log1pl(long double x)`. It delegates to `log1p`.

## Control Flow
Under `_LDBL_EQ_DBL`, the function returns `log1p(x)`. No implementation is emitted otherwise.

## Dependencies
Dependencies are `<math.h>`, `local.h`, `_LDBL_EQ_DBL`, and `log1p`.

## Integration Points
It is part of the long-double source list and provides the same-format public `log1pl` symbol.

## Risks
Accuracy near zero, pole behavior at `x == -1`, and domain handling below `-1` are inherited from `log1p`.

## Test/Build Signals
Tests should cover tiny values near zero, `-1`, values below `-1`, large values, infinities, NaNs, and comparison with `log1p`.
