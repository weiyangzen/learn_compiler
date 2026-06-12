# Research: sources/newlib-cygwin/newlib/libm/common/cosl.c

## Purpose
`cosl.c` provides `cosl` for double-equivalent long-double targets.

## Important APIs/Data Structures
The public API is `long double cosl(long double x)`. It calls `cos` when `_LDBL_EQ_DBL` is defined.

## Control Flow
The function delegates to the double cosine implementation. No function is compiled from this file for wider long-double targets.

## Dependencies
Dependencies are `<math.h>`, `local.h`, `_LDBL_EQ_DBL`, and `cos`.

## Integration Points
`cosl` is registered in the common long-double source list and fills the public trigonometric symbol for same-format ABIs.

## Risks
Large argument reduction and special-value behavior are inherited from `cos`. Misconfigured builds can produce duplicate or missing `cosl` symbols.

## Test/Build Signals
Tests should cover zeros, quadrant boundaries, large finite inputs, infinities, NaNs, and parity with `cos`.
