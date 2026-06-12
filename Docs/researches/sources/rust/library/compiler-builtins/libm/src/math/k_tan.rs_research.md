# Research: sources/rust/library/compiler-builtins/libm/src/math/k_tan.rs

## Purpose
Private f64 tangent kernel for reduced arguments, returning either `tan(x+y)` or `-1/tan(x+y)`.

## Important APIs/Data Structures
The API is `k_tan(x: f64, y: f64, odd: i32) -> f64`. The `T` coefficient array encodes the odd tangent polynomial; constants `PIO4` and `PIO4_LO` support the high-end interval transform.

## Control Flow
For `|x| >= 0.6744`, the function transforms around `pi/4`. It evaluates split polynomial terms, applies the big-interval reconstruction when needed, or computes accurate reciprocal form when `odd != 0`.

## Dependencies
Uses a private `zero_low_word` bit helper in the same file.

## Integration Points
Private import from `mod.rs`; used by tangent implementations outside this work item.

## Risks
Assumes reduced input and caller-handled `-0`. Reciprocal mode is sensitive to low-word truncation.

## Test/Build Signals
No inline tests. Optional `assert_no_panic` annotation is present.
