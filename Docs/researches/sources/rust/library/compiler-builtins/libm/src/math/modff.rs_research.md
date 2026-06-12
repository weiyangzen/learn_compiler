# Research: sources/rust/library/compiler-builtins/libm/src/math/modff.rs

## Purpose
Splits an f32 into fractional and integral parts.

## Important APIs/Data Structures
Public API is `modff(x: f32) -> (f32, f32)`, returning `(fractional, integral)`.

## Control Flow
Computes the unbiased exponent, detects values with no fractional or no integral part, preserves signed zero, handles NaN, and otherwise masks the mantissa to obtain the integral part.

## Dependencies
Uses f32 bit operations only.

## Integration Points
Exported by `mod.rs`; f32 counterpart to `modf.rs`.

## Risks
Bit masks and exponent limits must remain correct for f32. Subtraction `x - rv2` determines the fractional part and can expose signed-zero subtleties.

## Test/Build Signals
No inline tests. Optional `assert_no_panic` is present.
