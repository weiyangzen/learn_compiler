# Research: sources/rust/library/portable-simd/crates/core_simd/tests/f64_ops.rs

## Purpose
Instantiates the shared floating-point SIMD operation test suite for `f64` lanes.

## Important APIs/Data Structures
Uses `#[macro_use] mod ops_macros;` and expands `impl_float_tests! { f64, i64 }`. The generated tests cover arithmetic traits, classification masks, absolute value, reciprocal, angle conversion, sign/copy-sign, SIMD min/max/clamp, reductions, comparisons, and conversions to `i64` where relevant; this file uses the standard f64 lane type.

## Control Flow
The file delegates to macro expansion. `impl_float_tests!` emits const-generic property tests that compare vector operations with scalar operations, and `test_helpers::test_lanes!` expands them over selected lane counts with Miri throttling.

## Dependencies
Depends on `core_simd::simd`, `#![feature(portable_simd)]`, and, for broad lane coverage, the local `test_helpers` crate. Some tests add `wasm_bindgen_test` attributes for browser execution on `wasm32`. Floating comparisons use helper logic for bit equality, approximate equality, and target-specific subnormal flushing.

## Integration Points
Connects the generic floating operation suite to `Simd<f64, LANES>`, validating the floating API exposed by `core_simd::simd::num::SimdFloat` and the operator trait implementations used by downstream SIMD code.

## Risks
Floating tests are sensitive to NaN handling, signed zero, subnormal flushing on specific targets, backend intrinsic differences, and approximation tolerances. Macro-level changes can silently alter this concrete test's coverage. For f16, target gating means wasm SIMD coverage is intentionally absent until the compiler issue is resolved.

## Test/Build Signals
Successful test execution shows `f64` SIMD operations match scalar behavior within the helper-defined exact or approximate equality rules across generated lane counts.
