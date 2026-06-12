# Research: sources/newlib-cygwin/newlib/libm/common/logbl.c

## Purpose
`logbl.c` supplies the long-double exponent extraction function for same-format targets.

## Important APIs/Data Structures
The public API is `long double logbl(long double x)`. It delegates to `logb`.

## Control Flow
Under `_LDBL_EQ_DBL`, the function returns `logb(x)`. No implementation is emitted for distinct long-double formats.

## Dependencies
The file depends on `<math.h>`, `local.h`, `_LDBL_EQ_DBL`, and `logb`.

## Integration Points
It is part of `%C%_lsrc` and provides the public floating exponent API where long double and double are identical.

## Risks
Special values for zero, infinity, and NaN are inherited from `logb`. Misconfigured guards can conflict with a target-specific implementation.

## Test/Build Signals
Tests should cover normal values, subnormals, zero, infinities, NaNs, and parity with `logb`.
