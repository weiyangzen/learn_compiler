# Research: sources/newlib-cygwin/newlib/libm/common/ilogbl.c

## Purpose
`ilogbl.c` supplies the integer exponent extraction API for same-format long-double targets.

## Important APIs/Data Structures
The public API is `int ilogbl(long double x)`. Under `_LDBL_EQ_DBL`, it delegates to `ilogb`.

## Control Flow
The function returns `ilogb(x)` when compiled. No implementation is emitted on targets where long double differs from double.

## Dependencies
Dependencies are `<math.h>`, `local.h`, `_LDBL_EQ_DBL`, and `ilogb`.

## Integration Points
It is part of the common long-double source list and provides exponent classification behavior for the public API.

## Risks
Return values for zero, infinity, and NaN are inherited from `ilogb` and may involve `FP_ILOGB0` or `FP_ILOGBNAN`. Misconfigured guards can leave the symbol unresolved.

## Test/Build Signals
Tests should cover normal values, subnormals, zero, infinities, NaNs, and parity with `ilogb`.
