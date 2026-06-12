# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/floor.h

## Purpose

`floor.h` implements scalar double `_floor` using bit-level vector operations. It rounds toward negative infinity across the full double range supported by the SPU path.

## Important APIs/Data Structures

- Public inline: `double _floor(double x)`.
- Uses masks for sign, exponent, fractional bits, insertion of `-1.0`, and addend generation.
- Uses vector literal shuffles `swap_words` and `splat_hi` for 64-bit double manipulation in 32-bit vector lanes.

## Control Flow

The function promotes the scalar, extracts exponent/sign information, computes a mask of fractional bits to clear, computes an addend for negative non-integer values, inserts `-1.0` for small negative magnitudes where needed, applies mask/insert/add operations, and extracts lane 0.

## Dependencies

It depends on `<spu_intrinsics.h>` and `headers/vec_literal.h`.

## Integration Points

This is the scalar double floor helper. `floord2.h` provides the true vector equivalent and `expd2.h` depends on vector floor for range reduction.

## Risks

The bit-level add-with-carry path is fragile and tied to double layout. Special values such as NaNs and infinities are not handled by a separate branch; behavior follows the masks and SPU operations.

## Test/Build Signals

Tests should cover positive/negative fractional values, exact integers, values with no fractional bits, `-0`, small negative inputs between `-1` and `0`, denorms, infinities, and NaNs.
