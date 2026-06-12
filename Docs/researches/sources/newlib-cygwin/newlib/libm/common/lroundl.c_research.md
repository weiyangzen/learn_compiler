# Research: sources/newlib-cygwin/newlib/libm/common/lroundl.c

## Purpose
`lroundl.c` supplies half-away-from-zero long-double conversion to `long` for same-format targets.

## Important APIs/Data Structures
The public API is `long lroundl(long double x)`. It delegates to `lround`.

## Control Flow
With `_LDBL_EQ_DBL`, the wrapper returns `lround(x)`. No function body is emitted for distinct long-double formats.

## Dependencies
The file depends on `<math.h>`, `local.h`, `_LDBL_EQ_DBL`, and `lround`.

## Integration Points
It is part of `%C%_lsrc` and supplies the public long-double rounding conversion API.

## Risks
Range overflow and invalid exceptions are inherited from `lround`. Unlike `lrintl`, this function does not honor current rounding mode.

## Test/Build Signals
Tests should cover halfway values, positive and negative fractions, out-of-range inputs, infinities, NaNs, and comparison with `lround`.
