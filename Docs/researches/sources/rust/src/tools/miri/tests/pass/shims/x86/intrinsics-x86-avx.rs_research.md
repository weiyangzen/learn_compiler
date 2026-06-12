# Research: sources/rust/src/tools/miri/tests/pass/shims/x86/intrinsics-x86-avx.rs
## Purpose
This run-pass test validates Miri shims for AVX intrinsics on `x86_64` and `i686`. It compiles with `-C target-feature=+avx`, checks `is_x86_feature_detected!("avx")`, then exercises 128-bit and 256-bit AVX operations that are easy to get subtly wrong in an interpreter: floating-point min/max edge cases, rounding modes, comparisons, conversions, permutes, masked loads/stores, unaligned loads, and AVX test instructions.

## Important APIs/Data Structures
- Architecture imports come from `std::arch::x86::*` or `std::arch::x86_64::*` under `cfg(target_arch)`.
- Main SIMD types are `__m128`, `__m128d`, `__m128i`, `__m256`, `__m256d`, and `__m256i`.
- `test_avx()` is the single top-level test body and contains many nested `#[target_feature(enable = "avx")]` helpers.
- Assertion helpers transmute vector registers to arrays or compare masks: `assert_eq_m128`, `assert_eq_m128d`, `assert_eq_m128i`, `assert_eq_m256`, `assert_eq_m256d`, and `assert_eq_m256i`.
- `Unaligned<T>` wraps a byte plus `T` to deliberately create misaligned addresses for maskload, maskstore, and load tests.

## Control Flow
`main()` verifies AVX feature detection, enters `unsafe`, and calls `test_avx()`. The test body runs nested helpers sequentially. Early tests cover `_mm256_max_*` and `_mm256_min_*`, including signed zero and NaN source-operand behavior. Rounding helpers cover nearest, floor, ceil, and truncation for `f32x8` and `f64x4`, including `_MM_FROUND_CUR_DIRECTION`. Later sections exercise approximate reciprocal and reciprocal square root, dot product, horizontal add/subtract, immediate-controlled comparisons via local expected-result functions, numeric conversions, variable permutes, lane-crossing `permute2f128`, masked load/store behavior, `_mm256_lddqu_si256`, and `testz/testc/testnzc` on integer, `pd`, and `ps` masks.

## Dependencies
- Requires the Rust run-pass test harness to honor `//@only-target: x86_64 i686` and `//@compile-flags: -C target-feature=+avx`.
- Depends on AVX and baseline SSE/SSE2 types and constructors exposed by `std::arch`.
- Uses `std::mem::transmute` for exact bit comparisons, especially where floating-point equality is insufficient.
- Does not import helper modules; all comparison and unaligned-memory utilities are local to this file.

## Integration Points
This file is part of Miri's `tests/pass/shims/x86` suite and is a regression surface for AVX shim implementations. It integrates with the broader target-feature testing pattern by combining compile-time `target-feature`, runtime `is_x86_feature_detected!`, and unsafe intrinsic calls inside `#[target_feature]` scopes. The local helpers make it independent of neighboring SSE or AVX2 tests while still checking interactions with lower-width vector operations.

## Risks
- Floating-point corner cases are high risk: signed zero propagation, NaN source selection, current rounding direction assumptions, approximate reciprocal tolerances, and invalid conversion sentinel values can diverge from hardware semantics.
- Masked loads and stores rely on pointer arithmetic and deliberately unaligned storage; mistakes can hide as either incorrect lane masking or memory access bugs.
- Immediate operands for comparisons and permutes encode behavior in constants, so refactors must preserve the exact bit meaning rather than just the apparent lane order.
- The helper assertions use transmutes and lane masks; changing vector constructors or lane order can make failures look like shim issues.

## Test/Build Signals
- Primary command signal: run as a Miri pass test for `x86_64` or `i686` with `-C target-feature=+avx`.
- Expected runtime signal: `is_x86_feature_detected!("avx")` succeeds and all `assert_eq!`, vector assertions, and approximate comparisons pass.
- Useful failure signals include panics showing vector mismatch, approximate reciprocal drift beyond tolerance, invalid conversion results, or masked memory contents differing from expected sentinel-preserving values.
