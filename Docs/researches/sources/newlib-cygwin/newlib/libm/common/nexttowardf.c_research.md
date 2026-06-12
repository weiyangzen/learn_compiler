# Research: sources/newlib-cygwin/newlib/libm/common/nexttowardf.c

## Purpose
`nexttowardf.c` implements `nexttowardf` for configurations where `long double` is the same format as `double`.

## Important APIs/Data Structures
The public API is `float nexttowardf(float x, long double y)`. It uses `union fshape` to access float bits as `uint32_t`.

## Control Flow
If either input is NaN, it returns `x + y`. If `x == y`, it returns `y` converted to float. Otherwise it increments or decrements the float bit pattern one representable step toward `y`, handling zero by creating the smallest subnormal with the sign of `y`. It forces evaluation to raise overflow when stepping to infinity and underflow when stepping to zero or subnormal.

## Dependencies
The file depends on `<math.h>`, `<inttypes.h>`, and `local.h`. It is compiled only under `_LDBL_EQ_DBL`.

## Integration Points
`nexttowardf` is listed in the long-double source list because its signature depends on `long double`. It complements `nexttoward.c` and `nexttowardl.c` wrappers in same-format configurations.

## Risks
The implementation is guarded away when `long double` differs from `double`, so another implementation must provide the symbol on those targets. Bit stepping assumes IEEE-754 float layout. Exception-raising relies on volatile force-evaluation statements.

## Test/Build Signals
Tests should cover stepping from zero, sign changes, adjacent finite values, overflow to infinity, underflow to subnormal or zero, equality, and NaNs. Build signals include symbol availability for `_LDBL_EQ_DBL` targets.
