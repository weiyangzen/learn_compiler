# Research: sources/rust/src/tools/miri/tests/pass/shims/x86/intrinsics-x86-sse2.rs
## Purpose
This run-pass test validates Miri shims for SSE2 intrinsics on `x86_64` and `i686`. It checks SSE2 feature detection and covers integer vector arithmetic, shifts, packing, double-precision floating-point operations, comparisons, conversions, movemask, and `_mm_pause()`.

## Important APIs/Data Structures
- Architecture imports come from `std::arch::x86::*` or `std::arch::x86_64::*`.
- Main SIMD types are `__m128`, `__m128d`, and `__m128i`.
- `NAN: f64` supplies NaN inputs for double-precision comparison and conversion tests.
- `_mm_setr_epi64x` is defined locally to construct lane-ordered 64-bit integer vectors.
- Local assertion helpers compare `__m128`, `__m128d`, and `__m128i`, with integer vectors transmuted to `[u64; 2]`.

## Control Flow
`main()` checks `is_x86_feature_detected!("sse2")`, then calls `test_sse2()` under `unsafe`. The test body starts with `_mm_pause()`, unsigned averages, multiply-add, high-half multiply, unsigned 32-bit multiply, SAD, and scalar-count shifts for 16-, 32-, and 64-bit elements. It then checks float/integer packing and saturation, double-precision min/max including signed zero and NaN source behavior, square root, scalar and packed comparisons, ordered and unordered compare predicates, comparison-to-integer intrinsics, conversions between `pd`, `ps`, and integer forms, `x86_64`-only 64-bit conversions, scalar `sd`/`ss` conversions, and `_mm_movemask_pd`.

## Dependencies
- Requires `//@only-target: x86_64 i686`; SSE2 is expected for these configured runs.
- Depends on SSE and SSE2 intrinsics from `std::arch`.
- Uses `std::mem::transmute` for exact integer-vector comparisons and intentional bit inspection.
- Contains all helpers locally and imports no external fixture modules.

## Integration Points
This file is the main double-precision and integer-vector baseline for Miri's x86 shim tests. It integrates feature detection, scalar and packed floating-point semantics, integer saturation, shift count behavior, and architecture-specific 64-bit conversion availability. It also overlaps intentionally with the pause-specific negative-SSE2 test, which verifies `_mm_pause()` under a different feature configuration.

## Risks
- Double-precision min/max and comparisons must preserve x86 NaN and signed-zero behavior, not just Rust `f64` ordering.
- Shift operations must model x86 out-of-range count handling for each element width.
- Packing tests depend on signed versus unsigned saturation and narrowing order.
- Conversion tests include NaN, infinity, out-of-range, and precision-loss cases; changing expected sentinels would weaken shim validation.

## Test/Build Signals
- Primary command signal: run as a Miri pass test on `x86_64` or `i686`.
- Expected runtime signal: SSE2 feature detection succeeds and all nested assertions pass.
- Failures identify issues in SSE2 feature detection, integer lane arithmetic, shifts, packing, double comparisons, conversion edge cases, or movemask bit extraction.
