# Research: sources/newlib-cygwin/newlib/libm/common/lrintl.c

## Purpose
`lrintl.c` supplies current-rounding-mode conversion from long double to `long int` for same-format targets.

## Important APIs/Data Structures
The public API is `long int lrintl(long double x)`. It delegates to `lrint`.

## Control Flow
Under `_LDBL_EQ_DBL`, the wrapper returns `lrint(x)`. No implementation is produced for wider long-double formats.

## Dependencies
Dependencies are `<math.h>`, `local.h`, `_LDBL_EQ_DBL`, and `lrint`.

## Integration Points
It is in the common long-double source list and provides public integer conversion support.

## Risks
Result depends on active rounding mode and range of `long int`. Invalid exceptions for out-of-range inputs are inherited from `lrint`.

## Test/Build Signals
Tests should cover multiple rounding modes, halfway values, negatives, large out-of-range inputs, infinities, NaNs, and parity with `lrint`.
