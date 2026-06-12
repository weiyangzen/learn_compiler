# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/exp2f4.h

## Purpose

`exp2f4.h` implements `_exp2f4`, the four-lane vector float version of `2^x`. It mirrors the scalar `_exp2f` algorithm using SPU vector operations.

## Important APIs/Data Structures

- Public inline: `vector float _exp2f4(vector float x)`.
- Includes `<spu_intrinsics.h>` and `simdmath.h` for `SM_LN2`.
- Uses vector integer exponent `ix`, overflow/underflow masks, direct exponent-bit construction, and split polynomial accumulators `hi` and `lo`.

## Control Flow

Each lane is biased and converted to an integer exponent, reduced to a fractional value scaled by ln(2), checked for overflow/underflow, and reconstructed as `exp_int * exp_frac`. The fractional part is evaluated as a two-part polynomial to reduce dependency stalls; overflow bits are ORed into the final vector.

## Dependencies

It depends on SPU intrinsics and `simdmath.h` for constants and SIMD math environment definitions.

## Integration Points

Vector base-two exponential support is used directly by callers needing SIMD `exp2f`; `expf4.h` implements base-e exponential separately with `floorf4` and `ldexpf4`.

## Risks

The code is coupled to single-precision exponent layout and SPU overflow representation. Polynomial and reduction paths must be validated lane-wise because independent lanes can select different overflow/underflow masks.

## Test/Build Signals

Build signals include successful inclusion of `simdmath.h`. Runtime tests should compare all four lanes against reference `exp2f`, including mixed normal, overflow, underflow, and integer-boundary lanes.
