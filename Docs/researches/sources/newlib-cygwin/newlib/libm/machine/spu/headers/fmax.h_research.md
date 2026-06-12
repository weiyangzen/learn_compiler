# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/fmax.h

## Purpose

`fmax.h` implements scalar double `_fmax`, returning the larger numeric argument while trying to choose the non-NaN operand when only `x` is NaN.

## Important APIs/Data Structures

- Public inline: `double _fmax(double x, double y)`.
- Uses masks for sign and infinity to detect NaN in `x`.
- Computes `diff = x - y` and selects `x` or `y` using a word mask.

## Control Flow

The function promotes both inputs, detects whether `x` has exponent/mantissa bits beyond infinity, subtracts `y` from `x`, builds a selector that chooses `y` when `x` is NaN or when `y` is greater, and extracts the selected double.

## Dependencies

It depends on `<spu_intrinsics.h>` and `headers/vec_literal.h`.

## Integration Points

This is the scalar double maximum helper. It is independent from `fmaxf.h`, which uses a simpler float comparison path.

## Risks

The comments note double denorms equate to zero, so two denorm inputs can make `fmax(a,b)` differ from `fmax(b,a)`. NaN handling focuses on `x` detection and relies on subtraction/compare behavior for other cases.

## Test/Build Signals

Tests should cover ordered pairs, signed zeros, `x` NaN, `y` NaN, both NaNs, denorm pairs in both argument orders, and infinities.
