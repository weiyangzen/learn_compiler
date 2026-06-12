# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/erfcd2.h

## Purpose

`erfcd2.h` implements `_erfcd2`, the two-lane double-precision SPU complementary error function. It is the double vector backend for scalar `erfc` and shares the erf approximation utility macros.

## Important APIs/Data Structures

- Public inline: `vector double _erfcd2(vector double x)`.
- Constants include `0.5`, `0.0`, `1.0`, `2.0`, sign mask, and an approximation switch near `1.71f`.
- Uses `TAYLOR_ERF` for near-zero `1 - erf(x)` and `CONTFRAC_ERFC` for larger magnitudes.

## Control Flow

The function computes absolute value, sign, and square. For small magnitudes it evaluates Taylor `erf`, reapplies the sign, and subtracts from one. For larger magnitudes it evaluates the continued-fraction erfc of `abs(x)` and uses `erfc(-x) = 2 - erfc(x)` for negative lanes. It then selects by switch point and applies special cases for negative infinity, positive infinity, and denorm/NaN-like inputs.

## Dependencies

It includes `<spu_intrinsics.h>`, `expd2.h`, `recipd2.h`, `divd2.h`, and `erf_utils.h`.

## Integration Points

Scalar `_erfc` wraps this header. It integrates with the same utility macros as `_erfd2`, so coefficient or helper changes have paired effects on erf and erfc.

## Risks

The source comment notes potential accuracy improvements for `1.2 < x < 2.0` and around `2.5`, making those regions explicit risk areas. Negative-lane handling depends on bit-level sign extraction through a shuffle and arithmetic shift.

## Test/Build Signals

Build tests should compile the SPU double vector path. Numerical tests should emphasize zero, signed infinities, negative symmetry, switch point `1.71`, the noted `1.2..2.5` accuracy areas, and very large tails.
