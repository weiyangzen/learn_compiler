# Research: sources/newlib-cygwin/newlib/libm/common/llroundl.c

## Purpose
`llroundl.c` supplies long-double rounding to `long long int` for double-equivalent targets.

## Important APIs/Data Structures
The public API is `long long int llroundl(long double x)`. It delegates to `llround`.

## Control Flow
Under `_LDBL_EQ_DBL`, the wrapper returns `llround(x)`, which rounds halfway away from zero. No implementation is emitted for wider long-double targets.

## Dependencies
Dependencies are `<math.h>`, `local.h`, `_LDBL_EQ_DBL`, and `llround`.

## Integration Points
It is listed in `%C%_lsrc` and provides public integer conversion support.

## Risks
Overflow and invalid exception behavior are inherited from `llround`. This differs from `llrintl` because it does not use the current rounding mode.

## Test/Build Signals
Tests should cover halfway cases, positive and negative fractions, overflow-range inputs, infinities, NaNs, and comparison with `llround`.
