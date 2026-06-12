# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/fmin.h

## Purpose

`fmin.h` implements scalar double `_fmin`, returning the smaller numeric argument while trying to choose the non-NaN operand when only `x` is NaN.

## Important APIs/Data Structures

- Public inline: `double _fmin(double x, double y)`.
- Uses sign/infinity masks to detect NaN in `x`.
- Computes `diff = y - x` and selects between promoted arguments.

## Control Flow

The function promotes inputs, detects NaN in `x`, subtracts `x` from `y`, builds a selector that chooses `y` when `x` is NaN or when `x` is greater, and extracts the selected lane.

## Dependencies

It depends on `<spu_intrinsics.h>` and `headers/vec_literal.h`.

## Integration Points

This is the scalar double minimum helper and mirrors `fmax.h` with reversed comparison arithmetic.

## Risks

The same denorm caveat as `fmax.h` applies: double denorms compare as zero, so argument order can matter for two denorms. NaN behavior is not a full generic implementation for every ordering.

## Test/Build Signals

Tests should cover ordered values, signed zeros, NaNs in either operand, both NaNs, infinities, and denorm pairs in both orders.
