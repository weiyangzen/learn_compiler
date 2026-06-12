# Research: sources/newlib-cygwin/newlib/libm/common/erfcl.c

## Purpose
`erfcl.c` supplies the long-double complementary error function for double-equivalent targets.

## Important APIs/Data Structures
The public API is `long double erfcl(long double x)`. It wraps `erfc`.

## Control Flow
Under `_LDBL_EQ_DBL`, the function returns `erfc(x)`. Otherwise this source emits no implementation.

## Dependencies
The file depends on `<math.h>`, `local.h`, `_LDBL_EQ_DBL`, and `erfc`.

## Integration Points
It is part of `%C%_lsrc` and provides compatibility coverage for the public `erfcl` symbol.

## Risks
Accuracy and underflow behavior are those of `erfc`. Targets with a distinct `long double` require another implementation.

## Test/Build Signals
Tests should compare `erfcl` and `erfc` for negative, positive, zero, large, infinite, and NaN inputs.
