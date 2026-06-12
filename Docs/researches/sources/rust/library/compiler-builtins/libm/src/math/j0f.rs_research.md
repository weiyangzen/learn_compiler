# Research: sources/rust/library/compiler-builtins/libm/src/math/j0f.rs

## Purpose
Provides f32 order-zero Bessel functions `j0f` and `y0f`, mirroring the f64 implementation with single-precision coefficients and thresholds.

## Important APIs/Data Structures
Public APIs are `j0f(x: f32) -> f32` and `y0f(x: f32) -> f32`. Private helpers `common`, `pzerof`, and `qzerof` use interval-specific coefficient arrays for asymptotic correction.

## Control Flow
`j0f` treats NaN/inf first, reduces sign with `fabsf`, applies a small-x polynomial below 2, and uses asymptotic trig/sqrt composition above 2. `y0f` returns `-inf` at zero, NaN for negatives, and otherwise chooses small-range rational/log or large-range common code.

## Dependencies
Uses `cosf`, `fabsf`, `logf`, `sinf`, and `sqrtf`.

## Integration Points
Exported by `mod.rs`; `jnf.rs` uses `j0f` and `y0f` as base cases for integer-order Bessel functions.

## Risks
The source comments flag large ulp error near zeros. The file relies on exact bit thresholds and coefficient layout.

## Test/Build Signals
No inline tests. APIs are guarded with optional `assert_no_panic`.
