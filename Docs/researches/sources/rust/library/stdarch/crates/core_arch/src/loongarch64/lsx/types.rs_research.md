# Research: sources/rust/library/stdarch/crates/core_arch/src/loongarch64/lsx/types.rs

## Purpose

This file defines the public LoongArch LSX 128-bit SIMD register types exposed by `core_arch`, plus crate-private lane-specific vector wrappers used by intrinsic implementations. The public types model the C LSX register aliases from `lsxintrin.h`: `m128i` for integer bit patterns, `m128` for four `f32` lanes, and `m128d` for two `f64` lanes. All public APIs in this file are unstable behind `stdarch_loongarch`.

## Important APIs/Data Structures

- `m128i`: a `types!` macro-generated `#[repr(simd)]` public vector type backed by `2 x i64`. It is documented as a 128-bit bag of integer bits that may be interpreted as signed or unsigned 8-, 16-, 32-, or 64-bit lanes.
- `m128`: a public 128-bit vector representing `4 x f32`.
- `m128d`: a public 128-bit vector representing `2 x f64`.
- `__v16i8`, `__v8i16`, `__v4i32`, `__v2i64`, `__v16u8`, `__v8u16`, `__v4u32`, `__v2u64`, `__v4f32`, and `__v2f64`: crate-private `#[repr(simd)]` wrappers with explicit lane element types. These give implementation code concrete lane shapes without changing the public ABI surface.
- Transitional aliases `v16i8`, `v8i16`, `v4i32`, `v2i64`, `v16u8`, `v8u16`, `v4u32`, `v2u64`, `v4f32`, and `v2f64`: unstable public aliases mapping older-style vector names to `m128i`, `m128`, or `m128d`.

The `types!` macro also supplies `Copy`, `Clone`, `Debug`, `splat`, `as_array`, `as_mut_array`, and conversions to and from `crate::core_arch::simd::Simd<Elem, Len>` for the public register types.

## Control Flow

There is no runtime control flow in this file. Compilation expands the `types!` macro into concrete SIMD structs and trait impls, then declares additional crate-private SIMD structs and type aliases. Runtime behavior comes only from generated methods such as `splat`, `as_array`, and `as_mut_array` when consumers call them.

## Dependencies

- Depends on the crate-level `types!` macro from `sources/rust/library/stdarch/crates/core_arch/src/macros.rs`.
- Depends indirectly on `crate::intrinsics::simd::simd_splat`, `crate::core_arch::simd::Simd`, `crate::fmt`, `crate::convert`, and `crate::mem` through `types!` expansion.
- Uses Rust `#[repr(simd)]`, unstable feature attributes, and `#[allow(non_camel_case_types)]` for architecture-style naming.

## Integration Points

- The public `m128i`, `m128`, and `m128d` types are the ABI-facing LSX register types used by LoongArch64 LSX intrinsics re-exported from the `loongarch64` module.
- The crate-private `__v*` vector structs are likely transmute targets for intrinsic wrappers that need a specific lane interpretation.
- The transitional aliases preserve compatibility for users or generated code that still names vectors by lane layout.

## Risks

- ABI and layout assumptions are central: the documentation promises array-like memory order but warns function-call ABI may differ.
- `m128i` is intentionally polymorphic at the bit level; callers must use the correct intrinsic/lane interpretation or produce nonsensical results.
- The transitional aliases are explicitly temporary, so downstream code using them carries migration risk.
- `repr(simd)` and `types!` pointer casts rely on compiler-supported SIMD layout behavior.

## Test/Build Signals

- Successful compilation requires the unstable `stdarch_loongarch` gate for public use.
- Layout-sensitive code should be covered by architecture intrinsic tests that exercise conversions and lane reinterpretation.
- Build failures would likely surface as `repr(simd)`/feature-gate errors or as type mismatches in LSX intrinsic wrappers using these definitions.
