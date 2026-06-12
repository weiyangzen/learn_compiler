# Research: sources/rust/tests/codegen-llvm/simd-intrinsic/simd-intrinsic-float-log2.rs

## Purpose
This Rust compiler `codegen-llvm` test exercises portable SIMD floating-point intrinsic lowering for `log2`. It compiles a small library and uses LLVM IR `CHECK` assertions to pin the expected lowering for exported or test-facing routines such as `log2_32x2`, `log2_32x4`, `log2_32x8`, `log2_32x16`, `log2_64x4`; the file contains 14 FileCheck assertion lines centered on `@log2_32x2`, `<2 x float> @llvm.log2.v2f32`, `@log2_32x4`, `<4 x float> @llvm.log2.v4f32`.

## Important APIs/Data Structures
- Named functions: `log2_32x2`, `log2_32x4`, `log2_32x8`, `log2_32x16`, `log2_64x4`, `log2_64x2`, `log2_64x8`.
- Exported `#[no_mangle]` entry points: `log2_32x2`, `log2_32x4`, `log2_32x8`, `log2_32x16`, `log2_64x4`, `log2_64x2`, `log2_64x8`.
- Types, aliases, traits, or unions defined locally: No named items beyond the crate-level test harness.
- Intrinsic or LLVM names referenced: `simd_flog2`, `llvm.log2.v2f32`, `llvm.log2.v4f32`, `llvm.log2.v8f32`, `llvm.log2.v16f32`, `llvm.log2.v4f64`, `llvm.log2.v2f64`, `llvm.log2.v8f64`, `std::intrinsics::simd::simd_flog2`.

## Control Flow
Each public test function is intentionally thin: it accepts vector operands, calls one specific SIMD intrinsic, and returns the lowered value so FileCheck can inspect the direct LLVM intrinsic call or vector instruction shape.

## Dependencies
- Direct imports: `minisimd::*`, `std::intrinsics::simd::simd_flog2`.
- Path modules: `minisimd (../../auxiliary/minisimd.rs)`.
- External/test harness dependencies: Rust compiletest `codegen-llvm` FileCheck harness; `tests/auxiliary/minisimd.rs` helper module; nightly intrinsic APIs; nightly `repr_simd` support.

## Integration Points
This report belongs to the `codegen-llvm` test surface. The file integrates with compiletest through `//@` directives and with LLVM FileCheck through `// CHECK` comments; downstream compiler work should treat its expected IR as a regression contract for the specific optimization, ABI, intrinsic, or metadata behavior under test. The most visible integration assertions mention `@log2_32x2`, `<2 x float> @llvm.log2.v2f32`, `@log2_32x4`, `<4 x float> @llvm.log2.v4f32`, `@log2_32x8`, `<8 x float> @llvm.log2.v8f32`, `@log2_32x16`, `<16 x float> @llvm.log2.v16f32`, plus 6 more.

## Risks
unsafe operations are deliberate but make UB-sensitive optimizer assumptions part of the test.

## Test/Build Signals
Compiletest directives: `compile-flags: -C no-prepopulate-passes`. Nightly features enabled: `repr_simd`, `core_intrinsics`. FileCheck signal: 14 `CHECK` lines validate the emitted LLVM IR. The crate is built as a library so exported symbols are available for IR matching.
