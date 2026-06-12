# Research: sources/rust/src/tools/miri/tests/pass/shims/x86/intrinsics-x86-sse.rs
## Purpose
This run-pass test validates Miri shims for baseline SSE intrinsics on `x86_64` and `i686`. It checks SSE feature detection and exercises scalar and packed single-precision floating-point arithmetic, comparisons, conversions, movemask, approximate reciprocal operations, and prefetch hints.

## Important APIs/Data Structures
- Architecture imports come from `std::arch::x86::*` or `std::arch::x86_64::*`.
- Main SIMD type is `__m128`; scalar conversion tests also use `i32` and `i64` on `x86_64`.
- `NAN: f32` supplies NaN conversion and comparison inputs.
- `assert_approx_eq!` handles reciprocal and reciprocal-square-root tolerance checks.
- `test_sse()` contains the nested `#[target_feature(enable = "sse")]` helper functions and a local `assert_eq_m128` vector comparator.

## Control Flow
`main()` checks `is_x86_feature_detected!("sse")` and calls `test_sse()` under `unsafe`. The test body runs arithmetic helpers for `_mm_add_ss`, `_mm_sub_ss`, `_mm_mul_ss`, `_mm_div_ss`, square root, reciprocal, and reciprocal square root. It then verifies min/max semantics, many scalar and packed comparison predicates, ordered and unordered comparisons with NaN, comparison-to-integer intrinsics, float-to-integer and integer-to-float conversions including invalid-result sentinels, `x86_64`-only 64-bit conversions, `_mm_movemask_ps`, and several `_mm_prefetch` hint constants.

## Dependencies
- Requires `//@only-target: x86_64 i686`; no explicit compile flag is needed because SSE is a baseline feature for these test configurations.
- Depends on `std::arch` SSE intrinsics and `std::mem::transmute` for exact lane inspection.
- Uses local assertions only; no neighboring test helpers are imported.
- `#![allow(unnecessary_transmutes)]` keeps intentional bit-level comparisons quiet.

## Integration Points
This file is the baseline single-precision SIMD regression for Miri's x86 shim suite. Higher-level SSE2, SSE3, AVX, and AVX2 tests build on many of the same concepts, but this file independently verifies the SSE feature detector, scalar-lane preservation semantics, NaN comparison rules, and conversion edge behavior.

## Risks
- SSE comparisons have ordered and unordered NaN-specific behavior; mapping them to ordinary Rust comparisons can be wrong.
- Scalar intrinsics generally modify only the lowest lane and preserve the upper lanes from the first operand.
- Conversion results for NaN, infinity, and out-of-range values intentionally use architecture sentinel behavior, commonly `i32::MIN` or `i64::MIN`.
- Approximate reciprocal instructions allow tolerance but still require hardware-like approximation bounds.

## Test/Build Signals
- Primary command signal: run as a Miri pass test on `x86_64` or `i686`.
- Expected runtime signal: SSE feature detection succeeds and all arithmetic, comparison, conversion, movemask, and prefetch calls complete with expected assertions.
- Failures indicate issues in SSE feature detection, lane preservation, floating-point edge semantics, approximate operation tolerances, or integer conversion sentinels.
