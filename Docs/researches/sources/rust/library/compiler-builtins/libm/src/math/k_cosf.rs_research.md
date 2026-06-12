# Research: sources/rust/library/compiler-builtins/libm/src/math/k_cosf.rs

## Purpose
Provides the private f32 cosine kernel, computed in f64 and returned as f32.

## Important APIs/Data Structures
The API is `k_cosf(x: f64) -> f32`. Constants `C0` through `C3` approximate cosine on the reduced single-precision interval.

## Control Flow
The function evaluates a compact polynomial in `z=x*x`, splitting powers into `z`, `w=z*z`, and `w*z`, then casts the result to f32.

## Dependencies
No imports. It expects callers to perform argument reduction.

## Integration Points
Used by `sinf.rs`, `sincosf.rs`, `k_tanf` callers indirectly through trig paths, and `lgammaf_r.rs` reflection.

## Risks
The input type is f64 to preserve intermediate precision for f32 trigonometry; passing unreduced values would produce invalid approximations.

## Test/Build Signals
No inline tests. Optional `assert_no_panic` annotation is present.
