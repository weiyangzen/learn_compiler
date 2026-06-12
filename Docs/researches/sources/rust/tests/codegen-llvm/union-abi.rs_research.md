# Research: sources/rust/tests/codegen-llvm/union-abi.rs

## Purpose
This Rust compiler `codegen-llvm` test exercises platform ABI lowering coverage. It compiles a small library and uses LLVM IR `CHECK` assertions to pin the expected lowering for exported or test-facing routines such as `test_UnionI64x4`, `test_UnionI64x4_`, `test_UnionI64x4I64`, `test_UnionI64x4Tuple`, `test_UnionF32`; the file contains 8 FileCheck assertion lines.

## Important APIs/Data Structures
- Named functions: `test_UnionI64x4`, `test_UnionI64x4_`, `test_UnionI64x4I64`, `test_UnionI64x4Tuple`, `test_UnionF32`, `test_UnionF32F32`, `test_UnionF32U32`, `test_UnionU128`, `test_CUnionU128`, `test_UnionBool`.
- Exported `#[no_mangle]` entry points: `test_UnionI64x4`, `test_UnionI64x4_`, `test_UnionI64x4I64`, `test_UnionI64x4Tuple`, `test_UnionF32`, `test_UnionF32F32`, `test_UnionF32U32`, `test_UnionU128`, `test_CUnionU128`, `test_UnionBool`.
- Types, aliases, traits, or unions defined locally: `forward`, `Unhab`, `i64x4`, `UnionI64x4`, `UnionI64x4_`, `UnionI64x4I64`, `UnionI64x4Tuple`, `UnionF32`, `UnionF32F32`, `UnionF32U32`, `UnionU128`, `CUnionU128`, plus 1 more.

## Control Flow
The file exposes focused entry points through `test_UnionI64x4`, `test_UnionI64x4_`, `test_UnionI64x4I64`, `test_UnionI64x4Tuple`, `test_UnionF32`, `test_UnionF32F32`, plus 4 more. These routines keep the Rust surface small so the generated LLVM IR can be matched directly.

## Dependencies
- Direct imports: No direct `use` imports.
- Path modules: No `#[path]` helper modules.
- External/test harness dependencies: Rust compiletest `codegen-llvm` FileCheck harness; nightly `repr_simd` support.

## Integration Points
This report belongs to the `codegen-llvm` test surface. The file integrates with compiletest through `//@` directives and with LLVM FileCheck through `// CHECK` comments; downstream compiler work should treat its expected IR as a regression contract for the specific optimization, ABI, intrinsic, or metadata behavior under test. The file has 8 check lines without a compact repeated token summary.

## Risks
target-gated directives are part of the contract and can hide regressions if relaxed accidentally; unsafe operations are deliberate but make UB-sensitive optimizer assumptions part of the test.

## Test/Build Signals
Compiletest directives: `ignore-emscripten vectors passed directly`; `compile-flags: -Copt-level=3 -C no-prepopulate-passes`; `revisions: x86-sse x86-nosse bit32 bit64`; `[x86-sse] only-x86`; `[x86-sse] only-rustc_abi-x86-sse2`; `[x86-nosse] only-x86`; `[x86-nosse] ignore-rustc_abi-x86-sse2`; `[bit32] ignore-x86`; plus 3 more. Nightly features enabled: `repr_simd`. FileCheck signal: 8 `CHECK` lines validate the emitted LLVM IR. The crate is built as a library so exported symbols are available for IR matching.
