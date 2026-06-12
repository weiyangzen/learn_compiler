# Research: sources/newlib-cygwin/newlib/libm/common/expl.c

## Purpose
`expl.c` provides the `expl` long-double API for double-equivalent long-double targets.

## Important APIs/Data Structures
The public API is `long double expl(long double x)`. It delegates to `exp` under `_LDBL_EQ_DBL`.

## Control Flow
The function returns `exp(x)` directly. No implementation is emitted for distinct long-double formats.

## Dependencies
Dependencies are `<math.h>`, `local.h`, `_LDBL_EQ_DBL`, and `exp`.

## Integration Points
It is part of the common long-double source list and reuses the double natural exponential implementation for same-format ABIs.

## Risks
Precision and range are limited to double by target definition. Error handling and special cases are inherited from `exp`.

## Test/Build Signals
Tests should cover tiny inputs, overflow/underflow thresholds, infinities, NaNs, and parity with `exp`.
