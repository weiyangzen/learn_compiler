# Research: sources/newlib-cygwin/newlib/libm/common/expm1l.c

## Purpose
`expm1l.c` supplies `expm1l` on targets where `long double` is no wider than `double`.

## Important APIs/Data Structures
The public API is `long double expm1l(long double x)`. It wraps the double `expm1` function.

## Control Flow
When `_LDBL_EQ_DBL` is defined, the function returns `expm1(x)`. Otherwise no function body is compiled.

## Dependencies
The file depends on `<math.h>`, `local.h`, `_LDBL_EQ_DBL`, and `expm1`.

## Integration Points
It is included in `%C%_lsrc` and supplies the cancellation-aware exponential-minus-one API for same-format targets.

## Risks
Accuracy near zero depends entirely on the double `expm1` implementation. Wider long-double configurations require another provider.

## Test/Build Signals
Tests should cover values near zero, moderate positives/negatives, overflow/underflow boundaries, infinities, NaNs, and comparison with `expm1`.
