# Research: sources/rust/library/compiler-builtins/libm/src/math/k_sin.rs

## Purpose
Provides the private f64 sine kernel for already-reduced inputs near `[-pi/4, pi/4]`.

## Important APIs/Data Structures
The API is `k_sin(x: f64, y: f64, iy: i32) -> f64`. Constants `S1` through `S6` are polynomial coefficients.

## Control Flow
The function evaluates an odd sine polynomial. When `iy == 0`, it returns the direct polynomial; otherwise it compensates for the reduction tail `y` using the fdlibm rearranged expression.

## Dependencies
No imports.

## Integration Points
Used by `sin.rs`, `sincos.rs`, and `lgamma_r.rs`.

## Risks
The comments require callers to handle `-0` and tiny inputs where needed; this kernel does not preserve negative zero by itself.

## Test/Build Signals
No inline tests. Optional `assert_no_panic` annotation is present.
