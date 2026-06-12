# Research: sources/rust/library/stdarch/crates/core_arch/src/aarch64/sve/mod.rs

## Purpose

`mod.rs` is the entry point for Rust's unstable AArch64 SVE intrinsic module in `core_arch`. It declares the public SVE vector, predicate, tuple-vector, pattern, and prefetch-operation types that generated SVE intrinsic wrappers use, then re-exports the generated intrinsic surface from the sibling `generated` module.

## Important APIs and Data Structures

- `pub use self::generated::*` exposes the generated intrinsic functions behind the unstable `stdarch_aarch64_sve` feature.
- `svbool_t`, `svint*_t`, `svuint*_t`, and `svfloat*_t` are public scalable-vector wrapper structs created with `#[rustc_scalable_vector(...)]`.
- `svint*x{2,3,4}_t`, `svuint*x{2,3,4}_t`, and floating tuple types model ACLE tuple vectors for multi-vector load/store and related intrinsics.
- Internal `nxv*` integer vector types and `svbool{2,4,8}_t` predicate types adapt Rust signatures to LLVM scalable-vector lane-count requirements.
- `AsUnsigned`, `AsSigned`, and `SveInto<T>` are `pub(super)` unsafe conversion traits used by generated code to reinterpret signed/unsigned vectors, pointer types, scalar integers, and lane-specific predicates.
- `svpattern` is a `#[repr(i32)]` non-exhaustive enum for `PTRUE` lane-activation patterns such as `SV_VL1`, `SV_MUL3`, and `SV_ALL`.
- `svprfop` is a `#[repr(i32)]` non-exhaustive enum for SVE prefetch operations, encoding read/write, cache level, and retention policy.

## Control Flow

The module's runtime behavior is mostly type-level glue. Compilation first imports intrinsic and SIMD helpers for the generated module, declares `mod generated`, and re-exports generated intrinsics. Macro expansion then creates the SVE type universe: single vectors, tuple vectors, signed/unsigned reinterpretation impls, and internal predicate conversion impls.

The unsafe conversion flow is direct. Scalar and pointer signedness conversions use `transmute`; scalable-vector and tuple-vector conversions use `transmute_unchecked`; predicate conversions call LLVM SVE conversion intrinsics through `unsafe extern "C"` declarations with `link_name` values derived from the lane count. Every conversion method is annotated with `#[target_feature(enable = "sve")]`, so callers must only execute it when SVE is available.

At the end of the file, the module declares the public immediate-like enums and conditionally includes `ld_st_tests_aarch64.rs` for tests, excluding MSVC targets because of a noted nondeterministic FFR corruption concern.

## Dependencies

This file depends on `crate::intrinsics::{simd::*, *}` for compiler intrinsic symbols used directly here and by `generated.rs` through `super::*`. It depends on `crate::mem::transmute`, `transmute_unchecked` from the imported intrinsics, and `crate::marker::ConstParamTy` for enum use in const-generic intrinsic parameters. It also depends on Rust compiler-internal attributes such as `#[rustc_scalable_vector]`, `#[target_feature(enable = "sve")]`, and `#[unstable(feature = "stdarch_aarch64_sve", issue = "145052")]`, plus LLVM's `llvm.aarch64.sve.convert.{to,from}.svbool.*` intrinsics for predicate-lane adaptation.

## Integration Points

The central integration point is the generated SVE intrinsic module: generated wrappers rely on these public SVE wrapper types, internal `nxv*` and predicate variants, and conversion traits to map ACLE-like Rust APIs onto LLVM SVE intrinsic signatures. The public re-export makes this file the module boundary visible to users of `core::arch::aarch64::sve`.

The type declarations also integrate with rustc's scalable-vector ABI handling. `svpattern` and `svprfop` integrate with generated intrinsics that require compile-time constant pattern or prefetch operands. The conditional `ld_st_tests` module integrates load/store behavior checks with this module's type and intrinsic surface on test builds where the target environment is not MSVC.

## Risks

The highest risk is ABI and layout mismatch: the scalable-vector structs, tuple wrappers, and internal `nxv*` types must match rustc and LLVM expectations exactly. Unsafe transmutation assumes equivalent layouts between signed and unsigned forms; an incorrect pair would be undefined behavior. Predicate conversions are coupled to exact LLVM `link_name` strings and lane counts, so a wrong element count can produce invalid code generation or miscompiled predicate masks.

Feature gating is also delicate. The module exposes unstable APIs and uses SVE-only functions, so generated callers must preserve `target_feature` requirements and const-parameter expectations. The MSVC test exclusion documents a known platform risk around FFR corruption; changing test gating or load/store wrappers without resolving that underlying issue could reintroduce nondeterministic CI failures.

## Test and Build Signals

Useful build signals include successful compilation of `core_arch` for AArch64 targets with SVE enabled, successful expansion of the generated SVE module, and absence of ABI or improper-ctypes errors around scalable vectors and extern LLVM intrinsic declarations. Cross-target builds should confirm that `cfg_attr(target_arch = "aarch64", link_name = ...)` does not break non-AArch64 checking.

Runtime and test signals come from SVE intrinsic tests, especially the conditional `ld_st_tests_aarch64.rs` load/store tests on non-MSVC environments. Additional confidence comes from codegen tests that verify generated intrinsics lower to expected LLVM AArch64 SVE intrinsics, const-generic use of `svpattern` and `svprfop` accepts only valid enum operands, and signed/unsigned reinterpretation preserves bit patterns across scalar, pointer, vector, tuple-vector, and internal lane-count types.
