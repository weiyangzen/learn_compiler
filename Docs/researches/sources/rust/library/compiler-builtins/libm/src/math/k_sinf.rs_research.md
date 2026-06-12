# Research: sources/rust/library/compiler-builtins/libm/src/math/k_sinf.rs

## Purpose
Private f32 sine kernel, using f64 intermediates for a reduced argument and returning f32.

## Important APIs/Data Structures
The API is `k_sinf(x: f64) -> f32`. Constants `S1` through `S4` approximate `sin(x)/x`.

## Control Flow
Computes powers `z`, `w`, and `s=z*x`, evaluates the polynomial split, and casts to f32.

## Dependencies
No imports.

## Integration Points
Used by `sinf.rs`, `sincosf.rs`, and `lgammaf_r.rs`.

## Risks
The function assumes range-reduced input. Negative zero and tiny input behavior is handled by public callers, not the kernel.

## Test/Build Signals
No inline tests. Optional `assert_no_panic` is present.
