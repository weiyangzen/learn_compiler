# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/frexp.h

## Purpose

`frexp.h` implements scalar double `_frexp`, returning a normalized fraction and writing the binary exponent through a pointer.

## Important APIs/Data Structures

- Public inline: `double _frexp(double x, int *pexp)`.
- Uses exponent mask `0x7FF0000000000000`, replacement mantissa exponent `0.5`, and vector masks for denorm/zero handling.
- Writes `*pexp` from lane 0.

## Control Flow

The function promotes the input, replaces exponent bits with the exponent for `0.5`, detects zero or denorm exponent fields, clears the mantissa for those cases, computes `exp - 1022` for normal inputs, zeroes exponent for zero/denorm inputs, stores it, and extracts the normalized fraction.

## Dependencies

It depends on `<spu_intrinsics.h>` and `headers/vec_literal.h`.

## Integration Points

This is the scalar double decomposition helper for SPU libm.

## Risks

The source comment says double denorms are treated as zero and infinities/NaNs have undefined results. The function does not validate `pexp`.

## Test/Build Signals

Runtime tests should cover normal values, powers of two, zero, denorms, negative inputs, pointer write correctness, and documented undefined special values for awareness.
