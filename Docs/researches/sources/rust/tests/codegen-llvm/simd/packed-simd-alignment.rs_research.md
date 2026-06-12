# Research: sources/rust/tests/codegen-llvm/simd/packed-simd-alignment.rs

## Purpose
This Rust compiler `codegen-llvm` test exercises SIMD representation, layout, ABI, and optimization coverage. It compiles a small library and uses LLVM IR `CHECK` assertions to pin the expected lowering for exported or test-facing routines such as `load_f32x3`, `load_f32x4`, `add_f32x3`, `add_f32x4`; the file contains 8 FileCheck assertion lines centered on `load_f32x3`, `load_f32x4`, `add_f32x3`, `add_f32x4`.

## Important APIs/Data Structures
- Named functions: `load_f32x3`, `load_f32x4`, `add_f32x3`, `add_f32x4`.
- Exported `#[no_mangle]` entry points: `load_f32x3`, `load_f32x4`, `add_f32x3`, `add_f32x4`.
- Types, aliases, traits, or unions defined locally: `f32x3`, `f32x4`, `use`.
- Intrinsic or LLVM names referenced: `llvm.memcpy`, `simd_add`, `std::intrinsics::simd`.

## Control Flow
The file exposes focused entry points through `load_f32x3`, `load_f32x4`, `add_f32x3`, `add_f32x4`. These routines keep the Rust surface small so the generated LLVM IR can be matched directly.

## Dependencies
- Direct imports: `std::intrinsics::simd as intrinsics`.
- Path modules: No `#[path]` helper modules.
- External/test harness dependencies: Rust compiletest `codegen-llvm` FileCheck harness; nightly intrinsic APIs; nightly `repr_simd` support.

## Integration Points
This report belongs to the `codegen-llvm` test surface. The file integrates with compiletest through `//@` directives and with LLVM FileCheck through `// CHECK` comments; downstream compiler work should treat its expected IR as a regression contract for the specific optimization, ABI, intrinsic, or metadata behavior under test. The most visible integration assertions mention `load_f32x3`, `load_f32x4`, `add_f32x3`, `add_f32x4`.

## Risks
unsafe operations are deliberate but make UB-sensitive optimizer assumptions part of the test.

## Test/Build Signals
Compiletest directives: `compile-flags: -Cno-prepopulate-passes`. Nightly features enabled: `repr_simd`, `core_intrinsics`. FileCheck signal: 8 `CHECK` lines validate the emitted LLVM IR. The crate is built as a library so exported symbols are available for IR matching.
