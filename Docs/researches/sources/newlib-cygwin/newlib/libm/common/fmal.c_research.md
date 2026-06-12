# Research: sources/newlib-cygwin/newlib/libm/common/fmal.c

## Purpose
`fmal.c` provides fused multiply-add for long-double APIs on targets where long double equals double.

## Important APIs/Data Structures
The public API is `long double fmal(long double x, long double y, long double z)`. It delegates to `fma(x, y, z)`.

## Control Flow
The function calls the double fused multiply-add and returns its result when `_LDBL_EQ_DBL` is defined. Otherwise this source emits no implementation.

## Dependencies
Dependencies are `<math.h>`, `local.h`, `_LDBL_EQ_DBL`, and `fma`.

## Integration Points
`fmal` is part of `%C%_lsrc`, providing the public long-double FMA symbol for same-format targets.

## Risks
Correct single-rounding behavior is inherited from `fma`. A true wider `long double` target must not use this wrapper.

## Test/Build Signals
Tests should cover cancellation-sensitive multiply-add cases, infinities, NaNs, signed zeros, overflow, underflow, and comparison with `fma`.
