# Research: sources/newlib-cygwin/newlib/libm/common/nexttoward.c

## Purpose
`nexttoward.c` supplies the double `nexttoward` function for targets where `long double` is equivalent to `double`.

## Important APIs/Data Structures
The public API is `double nexttoward(double x, long double y)`. Under `_LDBL_EQ_DBL`, it delegates to `nextafter(x, y)`.

## Control Flow
The function returns `nextafter(x, y)` when compiled. It is inactive when `long double` has a distinct format because then the direction operand may carry more precision.

## Dependencies
The file includes `<math.h>` and `local.h`, and depends on `_LDBL_EQ_DBL` and `nextafter`.

## Integration Points
It is in the long-double source list because its ABI includes a `long double` argument. It complements `nexttowardf.c` and `nexttowardl.c`.

## Risks
Using `nextafter` is only correct when the direction operand has no extra precision beyond double. Wider long-double targets require separate behavior.

## Test/Build Signals
Tests should cover adjacent steps, direction equality, signed zeros, infinities, NaNs, overflow, underflow, and parity with `nextafter` on `_LDBL_EQ_DBL` builds.
