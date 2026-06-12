# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/frexpf.h

## Purpose

`frexpf.h` implements scalar float `_frexpf`, returning a normalized fraction and storing the exponent.

## Important APIs/Data Structures

- Public inline: `float _frexpf(float x, int *pexp)`.
- Uses float exponent mask `0x7F800000`, half constant `0.5f`, and vector exponent extraction.
- Writes the scalar exponent via `*pexp`.

## Control Flow

The function promotes `x`, replaces exponent bits to normalize the mantissa around one half, detects zero/denorm exponent fields, clears the mantissa for those cases, computes `exp - 126` for normal values, stores the exponent, and extracts lane 0.

## Dependencies

It depends on `<spu_intrinsics.h>` and `headers/vec_literal.h`.

## Integration Points

This is the scalar float decomposition helper for SPU libm.

## Risks

Denorms and zero produce zero fraction and exponent. There is no pointer validation and no explicit NaN/infinity handling.

## Test/Build Signals

Tests should cover normal positive/negative values, exact powers of two, zero, denorm behavior, and exponent pointer writes.
