# Research: sources/rust/library/stdarch/crates/core_arch/src/loongarch64/lsx/generated.rs

## Purpose

This generated file exposes Rust wrappers for LoongArch LSX intrinsics that map directly to LLVM `llvm.loongarch.lsx.*` intrinsics. It is the low-level binding layer for operations that are not implemented through the shared portable SIMD macro layer. The file header identifies `crates/stdarch-gen-loongarch/lsx.spec` as the source of truth and gives the regeneration command.

## Important APIs and Data Structures

- `unsafe extern "unadjusted"` block: declares hundreds of private `__lsx_*` functions with `#[link_name = "llvm.loongarch.lsx..."]`, using lane-specific internal vector types such as `__v16i8`, `__v8i16`, `__v4i32`, `__v2i64`, `__v4f32`, and `__v2f64`.
- Public `lsx_*` wrappers: each wrapper is `#[inline]`, `#[target_feature(enable = "lsx")]`, and unstable under `stdarch_loongarch`.
- Immediate wrappers use const generics and `#[rustc_legacy_const_generics(...)]`, with `static_assert_uimm_bits!` or `static_assert_simm_bits!` to enforce hardware immediate widths.
- Memory intrinsics such as `lsx_vld`, `lsx_vst`, `lsx_vldx`, `lsx_vstx`, and `lsx_vldrepl_*` are `unsafe` because they dereference raw pointers or encode address offsets.
- `transmute` is the conversion mechanism between public register wrappers (`m128i`, `m128`, `m128d`) and the internal LLVM ABI vector shapes.

## Control Flow

The control flow is deliberately shallow: public wrapper calls immediately transmute arguments into the ABI type, call the corresponding LLVM intrinsic declaration, then transmute the result back to the public type. Immediate forms first run a compile-time static assertion on the const generic. Store intrinsics end after passing the converted vector and pointer to the LLVM intrinsic.

Operations are organized by instruction families: rounded shifts, bit set/clear/reverse, immediate arithmetic, saturating operations, average operations, widening/narrowing, shuffles, floating conversion/comparison, multiply-high and widening multiply-add/subtract operations, rotate, load/store, branch-mask tests, and floating compare predicates.

## Dependencies

- Imports `crate::mem::transmute`.
- Imports `super::super::*`, which supplies LoongArch vector types, internal `__v*` SIMD structs, and compile-time immediate assertion macros.
- Depends on rustc/LLVM recognizing `llvm.loongarch.lsx.*` link names and the `extern "unadjusted"` ABI.
- Depends on the `lsx` target feature and, for a small group, combined features such as `lsx,frecipe`.

## Integration Points

- Re-exported by `lsx/mod.rs`, making these generated wrappers part of the public `core::arch::loongarch64` LSX API surface.
- Complements `lsx/portable.rs`: the portable file implements many simple arithmetic/logical intrinsics through Rust SIMD intrinsics, while this file binds to target-specific LLVM intrinsics for operations needing exact LSX instruction semantics.
- Tied to the generator spec. Manual edits are intentionally discouraged; changes should be made in `lsx.spec` and regenerated.
- Public wrapper signatures normalize many operations to `m128i`, `m128`, and `m128d`, hiding internal lane-specific ABI types from callers.

## Risks

- Since the file is generated, manual fixes can be overwritten and generator/spec drift can reintroduce bugs.
- `transmute` correctness depends on exact size and lane layout compatibility between public types and internal `__v*` declarations.
- Immediate bit-width checks are critical. Missing or wrong `static_assert_*` calls can allow invalid instruction encodings or miscompiled code.
- Raw pointer load/store wrappers are unsafe and rely on caller-provided address validity, alignment requirements, and target-feature safety.
- LLVM intrinsic names and signatures are external contracts. Any LLVM backend change or mismatch in lane signedness/return type could break code generation.

## Test and Build Signals

- A useful build signal is regenerating this file from `crates/stdarch-gen-loongarch/lsx.spec` and confirming no unexpected diff.
- Compile tests should cover representative wrappers from each signature shape: vector-vector, vector-vector-vector, immediate const-generic, memory load/store, scalar-return branch tests, and floating compare wrappers.
- Negative compile tests should verify out-of-range immediate constants fail through `static_assert_uimm_bits!` and `static_assert_simm_bits!`.
- Runtime or codegen tests on a LoongArch64 LSX target should confirm wrappers lower to the intended LSX instructions, especially memory and narrowing/saturating operations where type mismatches are most costly.
