# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/fdim.h

## Purpose

`fdim.h` implements scalar double `_fdim`, returning the positive difference `max(x - y, 0)` using SPU vector masking.

## Important APIs/Data Structures

- Public inline: `double _fdim(double x, double y)`.
- Uses `vec_double2 v` for `x - y` and a sign-derived mask from the high word.
- Includes vector literal support.

## Control Flow

The function computes `x - y`, splats the sign information, clears the result when the difference is negative, and extracts lane 0.

## Dependencies

It includes `<spu_intrinsics.h>` and `headers/vec_literal.h`.

## Integration Points

This scalar helper satisfies SPU libm positive-difference calls without calling a generic `fmax` routine.

## Risks

NaN and signed-zero behavior follows the raw subtract and sign-mask logic, not an explicit C99 `fdim` special-case table.

## Test/Build Signals

Tests should cover `x > y`, `x == y`, `x < y`, signed zeros, infinities, and NaN inputs against expected SPU libm semantics.
