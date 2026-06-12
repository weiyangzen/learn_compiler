# Research: sources/rust/library/compiler-builtins/libm/src/math/tgammaf.rs

## Purpose
This file implements the `f32` Gamma function wrapper.

## Important APIs/Data Structures
The public API is `pub fn tgammaf(x: f32) -> f32`. It imports the `f64` `tgamma` implementation from the sibling module.

## Control Flow
The function widens the `f32` input to `f64`, calls `tgamma`, then narrows the result back to `f32`. There is no separate single-precision approximation or branch table in this file.

## Dependencies
It depends entirely on `super::tgamma` and Rust primitive casts. The `assert_no_panic` cfg attribute can mark it for no-panic checking.

## Integration Points
This wrapper makes the `f64` Lanczos/reflection implementation serve the `f32` API. It inherits all special-case behavior from `tgamma`, then applies normal cast semantics to the final result.

## Risks
Any `f32`-specific libm expectations must be satisfied by `f64` computation plus narrowing. Rounding and overflow after the cast are not separately status-managed here.

## Test/Build Signals
No local tests are present. `tgammaf` tests should compare `f32` special cases, poles, factorials, overflow, underflow, and rounding against the expected single-precision libm behavior.
