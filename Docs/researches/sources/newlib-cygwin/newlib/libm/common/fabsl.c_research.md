# Research: sources/newlib-cygwin/newlib/libm/common/fabsl.c

## Purpose
`fabsl.c` implements the same-format long-double absolute value wrapper.

## Important APIs/Data Structures
The public API is `long double fabsl(long double x)`. It delegates to `fabs` under `_LDBL_EQ_DBL`.

## Control Flow
The function returns `fabs(x)` with no extra logic. No implementation is emitted for wider long-double targets.

## Dependencies
Dependencies are `<math.h>`, `local.h`, `_LDBL_EQ_DBL`, and `fabs`.

## Integration Points
It is part of the common long-double source list and supplies absolute value behavior for the public API.

## Risks
NaN payload/sign behavior follows the double implementation. The wrapper is only appropriate where the ABI says long double equals double.

## Test/Build Signals
Tests should cover positive/negative finite values, signed zeros, infinities, NaNs, and comparison with `fabs`.
