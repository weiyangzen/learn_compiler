# Research: sources/rust/tests/codegen-llvm/simd-intrinsic/simd-intrinsic-float-minmax.rs

## Purpose
This Rust compiler `codegen-llvm` test exercises portable SIMD floating-point intrinsic lowering for `minmax`. It compiles a small library and uses LLVM IR `CHECK` assertions to pin the expected lowering for exported or test-facing routines such as `fmin`, `fmax`; the file contains 4 FileCheck assertion lines centered on `@fmin`, `nsz <4 x float> @llvm.minimumnum.v4f32`, `@fmax`, `nsz <4 x float> @llvm.maximumnum.v4f32`.

## Important APIs/Data Structures
- Named functions: `fmin`, `fmax`.
- Exported `#[no_mangle]` entry points: `fmin`, `fmax`.
- Types, aliases, traits, or unions defined locally: No named items beyond the crate-level test harness.
- Intrinsic or LLVM names referenced: `llvm.minimumnum.v4f32`, `simd_minimum_number_nsz`, `llvm.maximumnum.v4f32`, `simd_maximum_number_nsz`, `std::intrinsics::simd::`.

## Control Flow
Each public test function is intentionally thin: it accepts vector operands, calls one specific SIMD intrinsic, and returns the lowered value so FileCheck can inspect the direct LLVM intrinsic call or vector instruction shape.

## Dependencies
- Direct imports: `minisimd::*`, `std::intrinsics::simd::*`.
- Path modules: `minisimd (../../auxiliary/minisimd.rs)`.
- External/test harness dependencies: Rust compiletest `codegen-llvm` FileCheck harness; `tests/auxiliary/minisimd.rs` helper module; nightly intrinsic APIs; nightly `repr_simd` support.

## Integration Points
This report belongs to the `codegen-llvm` test surface. The file integrates with compiletest through `//@` directives and with LLVM FileCheck through `// CHECK` comments; downstream compiler work should treat its expected IR as a regression contract for the specific optimization, ABI, intrinsic, or metadata behavior under test. The most visible integration assertions mention `@fmin`, `nsz <4 x float> @llvm.minimumnum.v4f32`, `@fmax`, `nsz <4 x float> @llvm.maximumnum.v4f32`.

## Risks
unsafe operations are deliberate but make UB-sensitive optimizer assumptions part of the test.

## Test/Build Signals
Compiletest directives: `compile-flags: -C no-prepopulate-passes`. Nightly features enabled: `repr_simd`, `core_intrinsics`. FileCheck signal: 4 `CHECK` lines validate the emitted LLVM IR. The crate is built as a library so exported symbols are available for IR matching.
