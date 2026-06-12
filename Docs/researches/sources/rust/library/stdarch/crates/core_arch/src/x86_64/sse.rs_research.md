# Research: sources/rust/library/stdarch/crates/core_arch/src/x86_64/sse.rs

## Purpose

`sse.rs` provides x86_64-specific SSE conversion intrinsics between the low `f32` lane of `__m128` and 64-bit integers.

## Important APIs/Data Structures

Public APIs are `_mm_cvtss_si64`, `_mm_cvttss_si64`, and `_mm_cvtsi64_ss`. The first two call LLVM externs; `_mm_cvtsi64_ss` uses `simd_insert!` and is a const function.

## Control Flow

The two float-to-int wrappers forward to `cvtss2si64` or `cvttss2si64`, preserving current-rounding versus truncating semantics. The int-to-float wrapper replaces lane 0 of the input vector with `b as f32` and preserves upper lanes.

## Dependencies

Dependencies are `crate::core_arch::x86::*`, LLVM SSE externs, `simd_insert!`, target feature `sse`, and `stdarch_test`.

## Integration Points

The module is re-exported from `x86_64/mod.rs` and extends the shared x86 SSE API with 64-bit integer conversion forms.

## Risks

Risks include floating-point exception and saturation behavior on out-of-range or NaN inputs, current MXCSR rounding mode dependence, and precision loss converting `i64` to `f32`.

## Test/Build Signals

Tests cover normal, negative, fractional, huge, tiny, NaN, and boundary-ish values for both rounded and truncating conversions, plus const lane insertion behavior.
