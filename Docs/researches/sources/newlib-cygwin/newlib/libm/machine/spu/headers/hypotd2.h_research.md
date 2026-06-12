# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/hypotd2.h

## Purpose

`hypotd2.h` implements `_hypotd2`, the two-lane double vector hypotenuse helper designed to avoid intermediate overflow in `sqrt(x*x + y*y)`.

## Important APIs/Data Structures

- Public inline: `vector double _hypotd2(vector double x, vector double y)`.
- Uses exponent and mantissa masks, double sign clearing, `1.0` bias, infinity constant, and `_sqrtd2`.
- Handles special cases noted in comments: zero partner, infinities, and infinity with NaN.

## Control Flow

The function clears signs, selects max/min by magnitude, extracts exponents and mantissas, factors out the larger exponent, adjusts the smaller operand's exponent relative to the larger one, zeros negligible smaller factors, computes `sqrt(max^2 + min^2)` on normalized values, rescales by the larger exponent, and forces positive infinity if `x` is infinity.

## Dependencies

It includes `<spu_intrinsics.h>` and `sqrtd2.h`.

## Integration Points

Scalar `_hypot` wraps this vector backend. It is a numerically safer primitive for code that needs double hypotenuse on SPU.

## Risks

Only `x` is explicitly checked for infinity in the final special case, so symmetry with `y` infinity relies on earlier max/min behavior and should be tested. Bit-level exponent factoring is sensitive to denorm and NaN encodings.

## Test/Build Signals

Runtime tests should cover large/small mixed magnitudes, zeros, both argument orders, infinities in either argument, NaNs, and overflow-prone pairs that would fail with direct squaring.
