# Research: sources/rust/tests/codegen-llvm/unchecked-float-casts.rs

## Purpose
This Rust compiler `codegen-llvm` test exercises LLVM codegen regression coverage. It compiles a small library and uses LLVM IR `CHECK` assertions to pin the expected lowering for exported or test-facing routines such as `f32_to_u32`, `f32_to_i32`, `f64_to_u16`; the file contains 14 FileCheck assertion lines centered on `@f32_to_u32`, `@f32_to_i32`.

## Important APIs/Data Structures
- Named functions: `f32_to_u32`, `f32_to_i32`, `f64_to_u16`.
- Exported `#[no_mangle]` entry points: `f32_to_u32`, `f32_to_i32`, `f64_to_u16`.
- Types, aliases, traits, or unions defined locally: No named items beyond the crate-level test harness.

## Control Flow
The file exposes focused entry points through `f32_to_u32`, `f32_to_i32`, `f64_to_u16`. These routines keep the Rust surface small so the generated LLVM IR can be matched directly.

## Dependencies
- Direct imports: No direct `use` imports.
- Path modules: No `#[path]` helper modules.
- External/test harness dependencies: Rust compiletest `codegen-llvm` FileCheck harness.

## Integration Points
This report belongs to the `codegen-llvm` test surface. The file integrates with compiletest through `//@` directives and with LLVM FileCheck through `// CHECK` comments; downstream compiler work should treat its expected IR as a regression contract for the specific optimization, ABI, intrinsic, or metadata behavior under test. The most visible integration assertions mention `@f32_to_u32`, `@f32_to_i32`.

## Risks
negative FileCheck assertions can become brittle when unrelated IR scheduling or helper calls change; unsafe operations are deliberate but make UB-sensitive optimizer assumptions part of the test.

## Test/Build Signals
Compiletest directives: `compile-flags: -C opt-level=3`; `ignore-wasm32 the wasm target is tested in `wasm_casts_*``. FileCheck signal: 14 `CHECK` lines validate the emitted LLVM IR. The crate is built as a library so exported symbols are available for IR matching.
