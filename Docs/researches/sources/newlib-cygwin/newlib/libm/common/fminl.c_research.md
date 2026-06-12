# Research: sources/newlib-cygwin/newlib/libm/common/fminl.c

## Purpose
`fminl.c` supplies the long-double minimum function for double-equivalent targets.

## Important APIs/Data Structures
The public API is `long double fminl(long double x, long double y)`. It delegates to `fmin`.

## Control Flow
The wrapper returns `fmin(x, y)` when `_LDBL_EQ_DBL` is defined and otherwise contributes no function body.

## Dependencies
Dependencies are `<math.h>`, `local.h`, `_LDBL_EQ_DBL`, and `fmin`.

## Integration Points
It appears in the common long-double source list and supplies the public `fminl` symbol for same-format targets.

## Risks
NaN handling and signed-zero selection are inherited from `fmin`. The file must be excluded as an implementation on true wider long-double targets.

## Test/Build Signals
Tests should cover ordered pairs, NaNs, signed zeros, infinities, and comparison with `fmin`.
