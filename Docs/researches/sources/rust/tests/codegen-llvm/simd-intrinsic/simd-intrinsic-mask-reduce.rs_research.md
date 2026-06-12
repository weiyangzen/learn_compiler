# Research: sources/rust/tests/codegen-llvm/simd-intrinsic/simd-intrinsic-mask-reduce.rs

## Purpose
This Rust compiler `codegen-llvm` test exercises SIMD mask reduction intrinsic lowering. It compiles a small library and uses LLVM IR `CHECK` assertions to pin the expected lowering for exported or test-facing routines such as `reduce_any_32x2`, `reduce_all_32x2`, `reduce_any_8x16`, `reduce_all_8x16`; the file contains 20 FileCheck assertion lines centered on `@reduce_any_32x2`, `i1 @llvm.vector.reduce.or.v2i1(<2 x i1> [[B]])`, `@reduce_all_32x2`, `i1 @llvm.vector.reduce.and.v2i1(<2 x i1> [[B]])`.

## Important APIs/Data Structures
- Named functions: `reduce_any_32x2`, `reduce_all_32x2`, `reduce_any_8x16`, `reduce_all_8x16`.
- Exported `#[no_mangle]` entry points: `reduce_any_32x2`, `reduce_all_32x2`, `reduce_any_8x16`, `reduce_all_8x16`.
- Types, aliases, traits, or unions defined locally: `mask32x2`, `mask8x16`.
- Intrinsic or LLVM names referenced: `simd_reduce_all`, `simd_reduce_any`, `simd_types_indirect`, `llvm.vector.reduce.or.v2i1`, `llvm.vector.reduce.and.v2i1`, `llvm.vector.reduce.or.v16i1`, `llvm.vector.reduce.and.v16i1`, `std::intrinsics::simd::`.

## Control Flow
Each public test function is intentionally thin: it accepts vector operands, calls one specific SIMD intrinsic, and returns the lowered value so FileCheck can inspect the direct LLVM intrinsic call or vector instruction shape.

## Dependencies
- Direct imports: `minisimd::*`, `std::intrinsics::simd::{simd_reduce_all, simd_reduce_any}`.
- Path modules: `minisimd (../../auxiliary/minisimd.rs)`.
- External/test harness dependencies: Rust compiletest `codegen-llvm` FileCheck harness; `tests/auxiliary/minisimd.rs` helper module; nightly intrinsic APIs; nightly `repr_simd` support.

## Integration Points
This report belongs to the `codegen-llvm` test surface. The file integrates with compiletest through `//@` directives and with LLVM FileCheck through `// CHECK` comments; downstream compiler work should treat its expected IR as a regression contract for the specific optimization, ABI, intrinsic, or metadata behavior under test. The most visible integration assertions mention `@reduce_any_32x2`, `i1 @llvm.vector.reduce.or.v2i1(<2 x i1> [[B]])`, `@reduce_all_32x2`, `i1 @llvm.vector.reduce.and.v2i1(<2 x i1> [[B]])`, `@reduce_any_8x16`, `i1 @llvm.vector.reduce.or.v16i1(<16 x i1> [[B]])`, `@reduce_all_8x16`, `i1 @llvm.vector.reduce.and.v16i1(<16 x i1> [[B]])`.

## Risks
unsafe operations are deliberate but make UB-sensitive optimizer assumptions part of the test.

## Test/Build Signals
Compiletest directives: `compile-flags: -C no-prepopulate-passes`. Nightly features enabled: `repr_simd`, `core_intrinsics`. FileCheck signal: 20 `CHECK` lines validate the emitted LLVM IR. The crate is built as a library so exported symbols are available for IR matching.
