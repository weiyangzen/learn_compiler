# Research: sources/rust/library/compiler-builtins/libm/src/math/sinhf.rs

## Purpose
Implements f32 hyperbolic sine.

## Important APIs/Data Structures
Public API is `sinhf(x: f32) -> f32`.

## Control Flow
The function extracts sign and absolute value bits. Below `log(FLT_MAX)` it uses `expm1f(absx)` with tiny, small, and larger finite formulas. At or above that threshold, it uses `2*h*k_expo2f(absx)`.

## Dependencies
Uses `expm1f` and `k_expo2f`.

## Integration Points
Exported by `mod.rs`.

## Risks
Overflow behavior depends on `k_expo2f` and exact threshold `0x42b17217`. Tiny inputs return `x`, preserving sign.

## Test/Build Signals
No inline tests. Optional `assert_no_panic` is present.
