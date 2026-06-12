# Research: sources/rust/library/stdarch/crates/core_arch/src/loongarch64/lasx/generated.rs

## Purpose

This generated file provides most of the Rust-facing LoongArch64 LASX intrinsic wrappers that lower directly to LLVM `llvm.loongarch.lasx.*` intrinsics. It is generated from `crates/stdarch-gen-loongarch/lasx.spec`, and the header explicitly instructs maintainers to update the spec and regenerate rather than hand-edit this file.

## Important APIs/Data Structures

The private API is a large `unsafe extern "unadjusted"` block containing `__lasx_*` declarations for LLVM LASX intrinsics. The public API is a parallel set of `pub fn lasx_*` wrappers, each marked `#[inline]`, `#[target_feature(enable = "lasx")]`, and `#[unstable(feature = "stdarch_loongarch", issue = "117427")]`. A few wrappers additionally require `#[target_feature(enable = "lasx,frecipe")]`.

The wrappers use public vector types from the parent LoongArch64 modules, such as `m256i`, `m256`, `m256d`, `m128i`, `m128`, and `m128d`, while extern declarations use LLVM-shaped vector aliases such as `__v32i8`, `__v16i16`, `__v8i32`, `__v4i64`, `__v8f32`, and `__v4f64`. `crate::mem::transmute` bridges between the public wrapper types and the backend intrinsic vector types.

## Control Flow

The control flow pattern is mechanical. A public wrapper receives public vector values and optional const-generic immediates, validates immediate ranges with `static_assert_uimm_bits!` when needed, transmutes inputs into the LLVM intrinsic vector type, calls the private `__lasx_*` intrinsic, and transmutes the result back to the public vector type.

Immediate wrappers use `#[rustc_legacy_const_generics(...)]` to preserve the historical argument position of immediate operands. Examples include shift, bit, saturation, shuffle, lane pick, and byte-immediate logical operations. Non-immediate wrappers pass vector operands directly. The tail of the file also exposes 128-bit lane utilities such as casts from LSX-sized vectors, concatenation into 256-bit LASX vectors, extraction of low/high 128-bit halves, and insertion into low/high halves.

## Dependencies

The file depends on the parent module for public and raw SIMD vector types via `use super::super::*`, on `crate::mem::transmute`, on immediate assertion macros, and on LLVM support for the declared LASX intrinsic names. It also depends on Rust target-feature checking for `lasx` and the additional `frecipe` feature where requested.

## Integration Points

`loongarch64/lasx/mod.rs` includes this file as `mod generated` and publicly re-exports it, making these wrappers part of the unstable LASX API surface. The generated wrappers complement `portable.rs`: this file covers operations that are intentionally bound to LLVM target intrinsics, while portable implementations cover operations expressible through generic Rust SIMD helpers.

The generation comment is an integration point with the `stdarch-gen-loongarch` tool and `lasx.spec`; source-of-truth changes should happen there so extern declarations, wrappers, target features, immediate widths, and names remain synchronized.

## Risks

The main risks are generation or spec drift, wrong immediate bit widths, wrong signedness/vector lane type in an extern declaration, and incorrect `transmute` pairing between public and raw vector types. Because every wrapper is a thin unsafe bridge to LLVM, a single generated signature mismatch can silently produce wrong code. Feature gating is also critical: calling LASX or `frecipe` wrappers without matching CPU support would be invalid for the generated machine code.

## Test/Build Signals

Strong signals include regenerating from `lasx.spec` without diffs, building the LoongArch64 stdarch crate with LASX enabled, compile-fail tests for immediate operands outside their declared bit widths, and codegen/assembly checks that representative wrappers lower to the intended LLVM LASX instructions. The 128-bit cast/concat/extract/insert helpers need lane-layout tests because their correctness depends on exact low/high half ordering.
