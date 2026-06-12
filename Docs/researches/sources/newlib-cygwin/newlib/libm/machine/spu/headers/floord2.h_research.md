# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/floord2.h

## Purpose

`floord2.h` implements `_floord2`, the two-lane double vector floor helper. It is the vector form of the scalar double bit-mask algorithm.

## Important APIs/Data Structures

- Public inline: `vector double _floord2(vector double in)`.
- Uses exponent and fractional masks, carry-aware `spu_addx`, `spu_genc`, shuffle masks, and sign-preserving selection.
- Constants include double sign bit and `-1.0` insertion value.

## Control Flow

For each lane, the function extracts the exponent, clamps the fractional shift, builds a mask of bits to replace, computes whether an addend is needed for negative non-integers, inserts `-1.0` for small negative values, clears fractional bits, and uses vector add-with-carry to form the floored double.

## Dependencies

It depends on `<spu_intrinsics.h>` and is guarded by `__SPU__`.

## Integration Points

`expd2.h` includes this helper for exponential range reduction. Other vector double math can include it directly for floor behavior.

## Risks

Correctness depends on 64-bit double values represented as paired 32-bit words and on shuffle/carry logic. Any lane-carry mistake can corrupt the low word of the result.

## Test/Build Signals

Runtime tests should cover both lanes independently with positive, negative, integer, fractional, small-magnitude, large-magnitude, denorm, infinity, and NaN values.
