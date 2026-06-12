# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/ldexp.h

## Purpose

`ldexp.h` implements scalar double `_ldexp`, computing `x * 2^exp` by constructing scaling factors in double exponent fields.

## Important APIs/Data Structures

- Public inline: `double _ldexp(double x, int exp)`.
- Clamps exponent adjustment to `[-2044, 2046]`.
- Splits the exponent into `e1` and `e2`, builds `2^e1` and `2^e2`, and multiplies both into `x`.

## Control Flow

The function promotes `x` and `exp`, clamps the exponent, halves it into two factors to cover underflow/overflow/denorm behavior more smoothly, constructs exponent-only doubles with biased exponent fields, multiplies `x * f1 * f2`, and extracts lane 0.

## Dependencies

It depends on `<spu_intrinsics.h>` and `headers/vec_literal.h`.

## Integration Points

This scalar helper provides double power-of-two scaling for SPU libm. `ldexpd2.h` is the vector counterpart, while `expd2.h` embeds similar scaling logic.

## Risks

The function relies on double exponent layout and does not explicitly raise standard floating exceptions. Clamping means extreme exponents saturate through the constructed-factor path rather than preserving the original integer magnitude.

## Test/Build Signals

Runtime tests should cover normal scaling, underflow, overflow, denorm production, zero, negative inputs, and very large positive/negative exponents.
