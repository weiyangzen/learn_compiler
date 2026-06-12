# Research: sources/rust/library/stdarch/crates/core_arch/src/arm_shared/neon/mod.rs

## Purpose

`neon/mod.rs` is the shared ARM NEON module body used by `arm` and `aarch64` architecture modules. It re-exports generated NEON intrinsic functions, defines the public NEON vector and multi-vector aggregate types, provides signedness reinterpretation helpers, and contains a large in-file test suite for selected hand-written and generated intrinsic behavior.

## Important APIs and Data Structures

- `pub use self::generated::*` exposes the generated NEON intrinsic API from the sibling `generated` module.
- `AsUnsigned` and `AsSigned` provide internal bit-preserving signedness conversion methods implemented through `transmute`.
- Polynomial aliases are defined as `p8 = u8`, `p16 = u16`, `p64 = u64`, and `p128 = u128`.
- `types!` declares base NEON vector wrappers such as `int8x8_t`, `uint8x16_t`, `poly16x8_t`, `float32x4_t`, `float16x4_t`, and `float16x8_t`.
- Repr-C aggregate structs model ARM multi-register tuple types, including `int8x8x2_t`, `uint16x8x4_t`, `poly8x16x3_t`, `float32x4x4_t`, `int64x2x2_t`, and corresponding signed, unsigned, polynomial, and floating aggregate families.
- `impl_sign_conversions_neon!` implements bidirectional reinterpretation for scalars, pointers, vector types, and vector tuple types.

## Control Flow

The module first imports the generated intrinsic definitions, then defines shared support traits and all data types required by those intrinsics. The generated API and the manually declared vector/tuple types meet at the function signatures: generated functions return and accept these wrapper types, while tests and users convert to portable SIMD vectors for assertions or further manipulation.

The test module is compiled only under `#[cfg(test)]`. It imports target-specific NEON exports, shared `test_support` helpers, portable SIMD vectors, and `simd_test`. The tests cover lane loads, duplicate loads, duplicate/move constructors, `vldrq_p128`/`vstrq_p128`, extension, addition, widening addition, bitwise operations, bit select, narrowing/widening moves, and other selected intrinsics. Many arithmetic and bitwise tests delegate to the shared harness functions such as `test_ari_u8`, `testq_bit_s32`, and `test_cmp_f32`.

## Dependencies

Core dependencies include `crate::core_arch::simd::*`, `crate::intrinsics::simd::*`, `crate::mem::transmute`, the local generated module, and the `types!` macro supplied by the core architecture infrastructure. Test-only dependencies include `stdarch_test::assert_instr`, `stdarch_test::simd_test`, architecture modules `arm` or `aarch64`, and `arm_shared::test_support`.

## Integration Points

This file is the type and re-export layer that makes generated NEON intrinsics usable from both `core::arch::arm::neon` and `core::arch::aarch64::neon`. Its tuple structs are used by table lookup, load/store multiple, and other intrinsics that operate on multiple vector registers. The `AsSigned`/`AsUnsigned` traits are internal glue for generated implementations that need bit-identical signedness changes without changing ABI layout.

## Risks

The largest risk is ABI or layout drift: NEON vector and tuple structs must match ARM register and memory layout expectations, and `repr(C)` tuple aggregates must remain compatible with generated intrinsic signatures. The signedness conversion traits rely on `transmute`, so any type-size mismatch would become a compile-time or soundness issue. Stability attributes differ between `arm` and non-`arm` targets, and `f16` has separate stabilization metadata. Tests are broad but not exhaustive, and feature-gated code may only run on specific target-feature combinations.

## Test and Build Signals

Build signals include successful generation/import of the `generated` module, type-checking of all vector tuple signatures, and no stability attribute regressions for target-specific builds. Runtime signals come from `#[simd_test(enable = "neon")]` and feature-specific tests such as `neon,aes`. Instruction-level signals can come from `assert_instr` where used in the test module. Failures commonly point to mismatched vector layouts, generated intrinsic signatures, target-feature gating, or lane-level semantic regressions.
