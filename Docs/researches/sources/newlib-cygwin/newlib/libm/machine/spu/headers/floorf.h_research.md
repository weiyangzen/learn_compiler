# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/floorf.h

## Purpose

`floorf.h` implements scalar float `_floorf`, with a full floating-point range default path and an optional integer-range path selected by `FLOOR_INTEGER_RANGE`.

## Important APIs/Data Structures

- Public inline: `float _floorf(float value)`.
- Integer-range path uses a union and scalar cast.
- Default path uses vector exponent extraction, fractional masks, addend selection, and insertion of `-1.0f`.

## Control Flow

With `FLOOR_INTEGER_RANGE`, the function biases positive values so casting truncates in the desired direction, then casts to int and back. In the default path it promotes the scalar, computes masks from the exponent, clears fractional bits, conditionally adds for negative non-integers, and extracts the result.

## Dependencies

It depends on `<spu_intrinsics.h>` and `headers/vec_literal.h`.

## Integration Points

This is the scalar float floor helper. `floorf4.h` is the four-lane vector counterpart, and `expf4.h` uses vector floor for range reduction.

## Risks

The optional integer-range path clamps behavior to 32-bit signed integer dynamic range. The full path treats denorms as zero and relies on SPU single-precision behavior for NaNs.

## Test/Build Signals

Build tests should cover both macro configurations if supported. Runtime tests should include positive/negative fractions, exact integers, `-0`, denorms, large values, and values outside the integer-range macro's promise.
