# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/exp2d2.h

## Purpose

`exp2d2.h` implements `_exp2d2`, the two-lane double SPU helper for computing `2^x`. It decomposes the input into an integer exponent and fractional part, approximates the fractional power, and patches exponent bits directly.

## Important APIs/Data Structures

- Public inline: `vector double _exp2d2(vector double vx)`.
- Polynomial coefficients `EXP_C00` through `EXP_C13` approximate `2^fraction`.
- Uses vectors `ix`, `exp`, `overflow`, `underflow`, `vxw`, `p1`, `p2`, and `out_of_range`.

## Control Flow

The function rounds `x + 0.5` through a float conversion to obtain an integer exponent, subtracts it to produce a fractional part, detects exponent overflow/underflow, evaluates a split 13th-order polynomial, shifts the integer exponent into the double exponent field, adds it into the polynomial result, and selects infinity or zero for out-of-range lanes.

## Dependencies

It depends on `<spu_intrinsics.h>` and SPU vector double support. It has no local include dependency on other math helpers.

## Integration Points

Scalar `_exp2` wraps this vector function. Other exponential code may use similar polynomial/range-reduction patterns but does not include this header directly in the listed set.

## Risks

The integer decomposition uses float conversion and SPU-specific correction for negative values; extreme, NaN, or non-finite inputs may not map to portable libm semantics beyond the explicit overflow/underflow masks. Polynomial accuracy is bounded to the reduced interval.

## Test/Build Signals

Build coverage requires SPU double intrinsics. Runtime tests should cover fractional values in `[0,1]`, large positive overflow, large negative underflow, integer boundaries, and negative fractional inputs near rounding transitions.
