# Research: sources/newlib-cygwin/newlib/libm/common/nexttowardl.c

## Purpose
`nexttowardl.c` supplies the long-double `nexttowardl` function for same-format long-double targets.

## Important APIs/Data Structures
The public API is `long double nexttowardl(long double x, long double y)`. It delegates to `nextafter(x, y)` under `_LDBL_EQ_DBL`.

## Control Flow
When compiled, the wrapper returns the next representable value from `x` toward `y` using the double `nextafter` implementation. No code is emitted for wider long-double formats.

## Dependencies
Dependencies are `<math.h>`, `local.h`, `_LDBL_EQ_DBL`, and `nextafter`.

## Integration Points
It is listed in `%C%_lsrc` and provides the public long-double stepping API for double-equivalent ABIs.

## Risks
Correctness relies on same-format long double; a wider direction type would require more precise comparison and stepping. Special-case behavior is inherited from `nextafter`.

## Test/Build Signals
Tests should cover zero, adjacent values, equality, infinities, NaNs, overflow, underflow, and comparison with `nextafter` on `_LDBL_EQ_DBL` targets.
