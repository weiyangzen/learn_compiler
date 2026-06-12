# Research: sources/rust/library/stdarch/crates/core_arch/src/arm_shared/neon/store_tests.rs

## Purpose

`store_tests.rs` validates ARM NEON `vst1` and `vst1q` store intrinsics shared by `arm` and `aarch64` NEON modules. It checks that each intrinsic writes the expected number of contiguous lanes to a raw mutable pointer and leaves surrounding memory untouched.

## Important APIs and Data Structures

- Tested intrinsics include `vst1_*` and `vst1q_*` variants for signed, unsigned, polynomial, `f16`, and `f32` element types.
- Test vectors are built with portable SIMD constructors such as `i8x16::new`, `u32x4::new`, `u64x2::new`, `f16x8::new`, and converted into NEON types with `.into()`.
- Output buffers are scalar arrays initialized to zero and intentionally sized one element larger than the vector being stored.
- Feature-sensitive cases include `p64` under `neon,aes` and `f16` under `neon,fp16`, with `f16` excluded for `arm64ec`.

## Control Flow

Each test initializes a zeroed scalar array, constructs a vector containing values `1..N`, and calls the unsafe store intrinsic with `vals[1..].as_mut_ptr()`. The assertions then check `vals[0]` remains zero and every written lane appears at the correct offset. This pattern verifies both the base pointer offset and the exact lane count for 64-bit and 128-bit vector stores.

## Dependencies

The file depends on `super::*` for NEON type aliases, target-specific `arm` or `aarch64` intrinsic exports, `crate::core_arch::simd::*` vector constructors, and `stdarch_test::simd_test`. It also depends on Rust's raw mutable pointer validity rules for unsafe stores.

## Integration Points

These tests run as part of the shared NEON test suite for both ARM and AArch64 targets. They pair directly with `load_tests.rs`, giving coverage for memory-to-vector and vector-to-memory single-register transfer paths across the same type families.

## Risks

The tests validate ordinary contiguous stores but do not cover unaligned allocation cases beyond whatever alignment the offset slice naturally provides. Unsafe pointer use is correct for the local arrays, but any intrinsic signature drift could turn into compile-time failures or incorrect writes. Feature-gated `p64` and `f16` coverage depends on target support, so CI must include those feature combinations to catch regressions.

## Test and Build Signals

Successful `simd_test` execution with `neon` indicates correct lane count, pointer offset handling, and scalar/vector conversion for common store variants. Additional `neon,aes` and `neon,fp16` runs are needed for polynomial-64 and half-precision stores. Assertion failures point to lane order, element width, or out-of-bounds/under-write behavior.
