# Research: sources/rust/library/stdarch/crates/core_arch/src/wasm32/relaxed_simd.rs

## Purpose

This file implements the stable wasm32 relaxed SIMD intrinsic wrappers. It exposes public `v128` APIs for relaxed swizzle, relaxed truncation, relaxed fused multiply-add variants, relaxed lane selection, relaxed floating min/max, relaxed Q15 multiplication, and relaxed dot-product operations.

## Important APIs and Data Structures

- The file imports `super::v128` and `crate::core_arch::simd`, using public `v128` at the API boundary and internal SIMD vector aliases for LLVM calls.
- The `unsafe extern "unadjusted"` block declares LLVM wasm relaxed SIMD intrinsics such as `llvm.wasm.relaxed.swizzle`, `llvm.wasm.relaxed.trunc.signed`, relaxed madd/nmadd variants, lane-select variants, relaxed min/max, Q15 multiply, and dot products.
- Public functions include `i8x16_relaxed_swizzle`, signed and unsigned `i32x4`/`u32x4` relaxed truncations from `f32x4` and `f64x2`, `f32x4_relaxed_madd`, `f32x4_relaxed_nmadd`, `f64x2_relaxed_madd`, `f64x2_relaxed_nmadd`, lane-select wrappers for 8-, 16-, 32-, and 64-bit lanes, relaxed floating min/max, `i16x8_relaxed_q15mulr`, `i16x8_relaxed_dot_i8x16_i7x16`, and `i32x4_relaxed_dot_i8x16_i7x16_add`.
- Unsigned aliases are exposed with `pub use`, for example `u8x16_relaxed_swizzle`, `u32x4_relaxed_laneselect`, and unsigned dot-product aliases.
- Each public wrapper is stable since Rust 1.82.0, uses `#[target_feature(enable = "relaxed-simd")]`, and has a `doc(alias)` matching the wasm instruction spelling.

## Control Flow

Each wrapper converts incoming `v128` values to the internal lane type required by its LLVM intrinsic, calls that intrinsic inside `unsafe`, and converts the returned internal SIMD vector back to `v128` with `.v128()`. Aliases do not add control flow; they expose signed implementations under unsigned names when the wasm instruction behavior is lane-bit based or otherwise shared.

The test module defines `compare_bytes`, which transmutes `v128` values to `[u8; 16]` and accepts any result in a provided set. Tests exercise relaxed nondeterminism by comparing against multiple allowed outputs for operations whose behavior may vary by implementation.

## Dependencies

The file depends on sibling `simd128` functionality for `v128` conversions and constructors used in tests, internal `simd` vector aliases from `core_arch::simd`, LLVM wasm relaxed SIMD intrinsic names, `#[target_feature(enable = "relaxed-simd")]`, and test-only `stdarch_test::assert_instr`. The test module also uses core arithmetic traits, `std::mem::transmute`, `std::num::Wrapping`, and `std::prelude::v1::*`.

## Integration Points

`wasm32/mod.rs` re-exports this module under stable `stdarch_wasm_relaxed_simd`, making these functions part of the public wasm32 intrinsic namespace. The implementation bridges public `v128` operations to internal `repr(simd)` vectors, so it depends on `simd.rs` aliases and on `simd128` methods such as `as_i8x16`, `as_f32x4`, `as_i32x4`, and `.v128()`. The test assertions tie each wrapper to the expected wasm instruction mnemonic.

## Risks

Relaxed SIMD has intentionally implementation-specific results for out-of-range truncation, NaN and signed-zero min/max behavior, swizzle indices outside the strict lane range, fused multiply-add rounding choices, Q15 saturation edge cases, and dot-product overflow. Tests must therefore allow all valid outputs rather than a single canonical result. ABI correctness is also important because all public `v128` values are reinterpreted as internal SIMD vectors before crossing the LLVM intrinsic boundary. A mismatch in `doc(alias)`, `assert_instr`, or LLVM `link_name` would silently point an API at the wrong wasm instruction until caught by tests or codegen checks.

## Test and Build Signals

Every public wrapper has a test-only `assert_instr` annotation for the expected relaxed SIMD instruction. The local tests cover relaxed swizzle, truncation edge cases, and madd/nmadd behavior by accepting multiple valid byte-level outputs. Build correctness depends on the `relaxed-simd` target feature, availability of the LLVM intrinsic symbols, and valid conversions between `v128` and internal `simd` vector aliases.
