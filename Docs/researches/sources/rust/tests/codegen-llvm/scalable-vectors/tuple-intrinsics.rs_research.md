# Research: sources/rust/tests/codegen-llvm/scalable-vectors/tuple-intrinsics.rs

## Purpose
This Rust compiler `codegen-llvm` test exercises AArch64 SVE scalable-vector ABI, intrinsic lowering, and debug-info coverage. It compiles a small library and uses LLVM IR `CHECK` assertions to pin the expected lowering for exported or test-facing routines such as `svcreate2_f32`, `svcreate3_f32`, `svcreate4_f32`, `svget2_f32`, `svset2_f32`; the file contains 18 FileCheck assertion lines centered on `@_RNvCsk3YxfLN8zWY_6tuples13svcreate3_f32`, `@_RNvCsk3YxfLN8zWY_6tuples13svcreate4_f32`.

## Important APIs/Data Structures
- Named functions: `svdup_n_f32`, `_svdup_n_f32`, `svcreate2_f32`, `svcreate3_f32`, `svcreate4_f32`, `svget2_f32`, `svset2_f32`, `test`.
- Exported `#[no_mangle]` entry points: `svcreate2_f32`, `svcreate3_f32`, `svcreate4_f32`, `svget2_f32`, `svset2_f32`.
- Types, aliases, traits, or unions defined locally: `svfloat32_t`, `svfloat32x2_t`, `svfloat32x3_t`, `svfloat32x4_t`.
- Intrinsic or LLVM names referenced: `llvm.aarch64.sve.dup.x.nxv4f32`, `std::intrinsics::simd::scalable::sve_tuple_create2`, `std::intrinsics::simd::scalable::sve_tuple_create3`, `std::intrinsics::simd::scalable::sve_tuple_create4`, `std::intrinsics::simd::scalable::sve_tuple_get::`, `std::intrinsics::simd::scalable::sve_tuple_set::`.

## Control Flow
The tests construct SVE-compatible wrapper values, pass them through exported functions, and rely on `target_feature` plus FileCheck labels to verify scalable-vector argument, return, tuple, or debug-info handling.

## Dependencies
- Direct imports: No direct `use` imports.
- Path modules: No `#[path]` helper modules.
- External/test harness dependencies: Rust compiletest `codegen-llvm` FileCheck harness; AArch64 target support; AArch64 SVE target features and LLVM scalable-vector types; nightly intrinsic APIs.

## Integration Points
This report belongs to the `codegen-llvm` test surface. The file integrates with compiletest through `//@` directives and with LLVM FileCheck through `// CHECK` comments; downstream compiler work should treat its expected IR as a regression contract for the specific optimization, ABI, intrinsic, or metadata behavior under test. The most visible integration assertions mention `@_RNvCsk3YxfLN8zWY_6tuples13svcreate3_f32`, `@_RNvCsk3YxfLN8zWY_6tuples13svcreate4_f32`.

## Risks
target-gated directives are part of the contract and can hide regressions if relaxed accidentally; unsafe operations are deliberate but make UB-sensitive optimizer assumptions part of the test.

## Test/Build Signals
Compiletest directives: `skip-filecheck`; `only-aarch64`. Nightly features enabled: `abi_unadjusted`, `core_intrinsics`, `link_llvm_intrinsics`, `rustc_attrs`. FileCheck signal: 18 `CHECK` lines validate the emitted LLVM IR. The crate is built as a library so exported symbols are available for IR matching.
