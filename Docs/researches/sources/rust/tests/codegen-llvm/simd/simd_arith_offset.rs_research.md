# Research: sources/rust/tests/codegen-llvm/simd/simd_arith_offset.rs

## Purpose
This Rust compiler `codegen-llvm` test exercises SIMD representation, layout, ABI, and optimization coverage. It compiles a small library and uses LLVM IR `CHECK` assertions to pin the expected lowering for exported or test-facing routines such as `smoke`; the file contains 2 FileCheck assertion lines centered on `smoke`.

## Important APIs/Data Structures
- Named functions: `smoke`.
- Exported `#[no_mangle]` entry points: `smoke`.
- Types, aliases, traits, or unions defined locally: `of`, `SimdConstPtr`.
- Intrinsic or LLVM names referenced: `simd_arith_offset`, `std::intrinsics::simd::simd_arith_offset`.

## Control Flow
The file exposes focused entry points through `smoke`. These routines keep the Rust surface small so the generated LLVM IR can be matched directly.

## Dependencies
- Direct imports: `std::intrinsics::simd::simd_arith_offset`, `minisimd::*`.
- Path modules: `minisimd (../../auxiliary/minisimd.rs)`.
- External/test harness dependencies: Rust compiletest `codegen-llvm` FileCheck harness; `tests/auxiliary/minisimd.rs` helper module; nightly intrinsic APIs; nightly `repr_simd` support.

## Integration Points
This report belongs to the `codegen-llvm` test surface. The file integrates with compiletest through `//@` directives and with LLVM FileCheck through `// CHECK` comments; downstream compiler work should treat its expected IR as a regression contract for the specific optimization, ABI, intrinsic, or metadata behavior under test. The most visible integration assertions mention `smoke`.

## Risks
target-gated directives are part of the contract and can hide regressions if relaxed accidentally; unsafe operations are deliberate but make UB-sensitive optimizer assumptions part of the test.

## Test/Build Signals
Compiletest directives: `compile-flags: -C no-prepopulate-passes`; `only-64bit (because the LLVM type of i64 for usize shows up)`. Nightly features enabled: `repr_simd`, `core_intrinsics`. FileCheck signal: 2 `CHECK` lines validate the emitted LLVM IR. The crate is built as a library so exported symbols are available for IR matching.
