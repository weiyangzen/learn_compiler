# Research: sources/rust/library/stdarch/crates/core_arch/src/arm_shared/neon/load_tests.rs

## Purpose

`load_tests.rs` validates ARM NEON `vld1` and `vld1q` load intrinsics shared by the `arm` and `aarch64` NEON modules. It checks that each load reads the correct contiguous lanes from a raw pointer for signed, unsigned, polynomial, and floating-point element types.

## Important APIs and Data Structures

- Tested intrinsics include `vld1_*` and `vld1q_*` variants for `s8/s16/s32/s64`, `u8/u16/u32/u64`, `p8/p16/p64`, `f16`, and `f32`.
- Expected values are expressed with portable SIMD vector constructors such as `i8x8::new`, `u16x8::new`, `u64x2::new`, `f16x4::new`, and `f32x4::new`.
- Polynomial scalar aliases `p8`, `p16`, and `p64` come from the parent NEON module.
- Tests import the architecture NEON namespace from `crate::core_arch::arm::*` or `crate::core_arch::aarch64::*` depending on target architecture.

## Control Flow

Each test builds an array one element larger than the target vector, takes `a[1..].as_ptr()`, calls one unsafe NEON load intrinsic, converts the result back into a portable SIMD vector with `from`, and compares it against an expected lane sequence. The one-element offset is intentional: it confirms pointer addressing and lane count rather than just loading from the array base.

Feature-gated tests use `#[simd_test(enable = "...")]`. Most require `neon`; `p64` loads require `neon,aes`; `f16` loads require `neon,fp16` and are excluded for `arm64ec`.

## Dependencies

This file depends on the parent NEON module via `use super::*`, architecture-specific intrinsic exports, `crate::core_arch::simd::*` vector helper types, `stdarch_test::simd_test`, and Rust's unsafe raw pointer load semantics.

## Integration Points

The tests are included by both `arm::neon` and `aarch64::neon` test builds. They exercise public intrinsics re-exported from the generated NEON implementation and complement `store_tests.rs`, which checks the reverse memory operation. The feature strings used by `simd_test` are part of stdarch's target-feature test orchestration.

## Risks

The tests assume little semantic ambiguity for contiguous loads but still rely on unsafe pointers being valid and sufficiently aligned or accepted by the intrinsic lowering. `f16` and polynomial-64 coverage is feature-sensitive, so regressions may be missed on targets lacking `fp16` or `aes`. Because values are simple increasing sequences, these tests catch lane order and width mistakes but not all alignment, aliasing, or trap behavior.

## Test and Build Signals

Strong signals are successful `stdarch_test` execution on ARM/AArch64 NEON targets with `neon`, plus separate `aes` and `fp16` feature coverage. Build failures usually indicate missing intrinsic exports, wrong type signatures, or invalid target-feature gating. Runtime assertion failures indicate incorrect lane order, lane width, pointer offset handling, or vector conversion behavior.
