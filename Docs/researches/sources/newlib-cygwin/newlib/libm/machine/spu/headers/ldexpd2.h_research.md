# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/ldexpd2.h

## Purpose

`ldexpd2.h` implements `_ldexpd2`, the two-lane double vector helper for multiplying each lane by a lane-specific power of two.

## Important APIs/Data Structures

- Public inline: `vector double _ldexpd2(vector double x, vector signed long long llexp)`.
- Shuffles 64-bit exponent lanes into 32-bit integer positions.
- Clamps exponents to `[-2044, 2046]` and builds two scaling factors.

## Control Flow

The function shuffles the signed-long-long exponent vector into integer lanes, clamps it, splits it into `e1` and `e2`, constructs double factors `2^e1` and `2^e2`, multiplies both factors into `x`, and returns the vector result.

## Dependencies

It depends on `<spu_intrinsics.h>` and is guarded by `__SPU__`.

## Integration Points

This is the vector double scaling helper corresponding to scalar `_ldexp`; exponential code also embeds related logic.

## Risks

The exponent shuffle assumes the caller passes exponents in the expected 64-bit vector layout. Like the scalar version, exception behavior is implicit in SPU multiplication rather than explicit fenv logic.

## Test/Build Signals

Runtime tests should cover both lanes with different exponents, underflow, overflow, zero, negative values, and exponent layout correctness.
