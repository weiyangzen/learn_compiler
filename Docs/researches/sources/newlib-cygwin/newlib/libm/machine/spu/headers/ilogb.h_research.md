# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/ilogb.h

## Purpose

`ilogb.h` implements scalar double `_ilogb`, returning the unbiased binary exponent with explicit handling for zero, denormals, infinities, and NaNs.

## Important APIs/Data Structures

- Public inline: `int _ilogb(double x)`.
- Includes `<limits.h>` and `<math.h>` for `FP_ILOGB0` and `FP_ILOGBNAN`.
- Uses exponent mask `0x7FF`, mantissa extraction, and `spu_cntlz` for denormal exponent computation.

## Control Flow

The function promotes `x`, extracts exponent and mantissa, counts leading zeros across the mantissa for denorm/zero detection, computes normal exponent as `exp - 1023`, substitutes a denorm exponent when exponent is zero and mantissa nonzero, returns `FP_ILOGB0` for zero, and returns `FP_ILOGBNAN` for max exponent values.

## Dependencies

It depends on `<spu_intrinsics.h>`, `headers/vec_literal.h`, `<limits.h>`, and `<math.h>`.

## Integration Points

This scalar helper underpins SPU libm exponent classification for double values.

## Risks

Denormal handling uses paired-word leading-zero logic; errors there affect only subnormal exponents. The implementation maps both infinity and NaN to `FP_ILOGBNAN` as documented in the source comment.

## Test/Build Signals

Tests should cover normal powers of two, fractional normals, zero, denormals of varying leading-zero counts, infinities, NaNs, and negative inputs.
