# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/expm1f4.h

## Purpose

`expm1f4.h` implements `_expm1f4`, the four-lane float vector helper for `exp(x) - 1` with a rational small-input path.

## Important APIs/Data Structures

- Public inline: `vector float _expm1f4(vector float x)`.
- Coefficient sets `EXPM1F4_P0..P4` and `EXPM1F4_Q0..Q4`.
- Includes `expf4.h` for direct exponential and `divf4.h` for vector division.

## Control Flow

The function flags lanes outside approximately `[-0.4, 0.35]` for direct `_expf4(x) - 1`. For lanes inside the range it evaluates numerator and denominator polynomials, divides them with `_divf4`, and selects the rational or direct result by mask.

## Dependencies

It depends on SPU intrinsics plus the vector float exponential and division helpers.

## Integration Points

Scalar `_expm1f` wraps this vector function. It is also a consumer of `_expf4` and `_divf4`, so changes to those primitives directly affect small and large input behavior.

## Risks

The comment says `[-0.5,0.5]` but the code uses `[-0.4,0.35]`, so boundary tests should follow the code. Division approximation and `_expf4` scaling behavior are inherited risks.

## Test/Build Signals

Build validation requires `expf4.h` and `divf4.h`. Runtime tests should cover tiny values, both threshold edges, mixed-lane direct/rational selection, and overflow/underflow inherited from `_expf4`.
