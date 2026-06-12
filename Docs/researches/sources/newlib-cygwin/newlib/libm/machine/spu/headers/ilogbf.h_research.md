# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/ilogbf.h

## Purpose

`ilogbf.h` implements scalar float `_ilogbf`, returning the unbiased exponent for SPU single precision.

## Important APIs/Data Structures

- Public inline: `int _ilogbf(float x)`.
- Includes `<limits.h>`, `<math.h>`, and `headers/vec_literal.h`.
- Extracts the eight-bit exponent and returns `FP_ILOGB0` when it is zero.

## Control Flow

The function promotes the float, extracts exponent bits, subtracts the bias `127`, selects `FP_ILOGB0` for zero exponent fields, and extracts the integer lane.

## Dependencies

It depends on `<spu_intrinsics.h>`, `<limits.h>`, `<math.h>`, and vector literal macros.

## Integration Points

This is the scalar float exponent-classification helper for SPU libm.

## Risks

The comment states single-precision floats do not support infinities and NaNs and denorms are treated as zero, so behavior intentionally differs from full IEEE `ilogbf`.

## Test/Build Signals

Runtime tests should cover normal powers of two, fractional normals, zero, denorm-like inputs, and any target-specific special values.
