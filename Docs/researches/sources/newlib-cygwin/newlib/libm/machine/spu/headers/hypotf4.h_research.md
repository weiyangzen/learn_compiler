# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/hypotf4.h

## Purpose

`hypotf4.h` implements `_hypotf4`, the four-lane float vector hypotenuse helper with exponent factoring to avoid overflow during squaring.

## Important APIs/Data Structures

- Public inline: `vector float _hypotf4(vector float x, vector float y)`.
- Uses exponent/mantissa masks, sign clearing, `1.0f` bias, infinity constant, and `_sqrtf4`.
- Processes four lanes independently.

## Control Flow

The function clears signs, chooses per-lane max/min magnitudes, extracts and factors the larger exponent, adjusts the smaller exponent relative to it, zeros too-small contributions, computes square root of normalized sum of squares, rescales by the larger exponent, and selects infinity for infinite `x` lanes.

## Dependencies

It includes `<spu_intrinsics.h>` and `sqrtf4.h`.

## Integration Points

Scalar `_hypotf` wraps this vector backend. Other vector float code can use it directly for stable distance calculations.

## Risks

As in the double path, the final explicit infinity check names `x`; mixed infinity in `y` should be verified. SPU single-precision special-value support is limited, and tail behavior is bit-layout dependent.

## Test/Build Signals

Runtime tests should cover mixed lanes with zeros, large values, small values, argument swaps, infinities, and direct-squaring overflow cases.
