# Research: sources/rust/tests/codegen-llvm/some-global-nonnull.rs

## Purpose
This Rust compiler `codegen-llvm` test exercises LLVM codegen regression coverage. It compiles a small library and uses LLVM IR `CHECK` assertions to pin the expected lowering for exported or test-facing routines such as `test`; the file contains 3 FileCheck assertion lines centered on `@test`, `void @ext_fn0()`.

## Important APIs/Data Structures
- Named functions: `test`, `test_inner`, `inner0`, `ext_fn0`.
- Exported `#[no_mangle]` entry points: `test`.
- Types, aliases, traits, or unions defined locally: No named items beyond the crate-level test harness.

## Control Flow
The file exposes focused entry points through `test`. These routines keep the Rust surface small so the generated LLVM IR can be matched directly.

## Dependencies
- Direct imports: No direct `use` imports.
- Path modules: No `#[path]` helper modules.
- External/test harness dependencies: Rust compiletest `codegen-llvm` FileCheck harness.

## Integration Points
This report belongs to the `codegen-llvm` test surface. The file integrates with compiletest through `//@` directives and with LLVM FileCheck through `// CHECK` comments; downstream compiler work should treat its expected IR as a regression contract for the specific optimization, ABI, intrinsic, or metadata behavior under test. The most visible integration assertions mention `@test`, `void @ext_fn0()`.

## Risks
unsafe operations are deliberate but make UB-sensitive optimizer assumptions part of the test.

## Test/Build Signals
Compiletest directives: `compile-flags: -Copt-level=3`. FileCheck signal: 3 `CHECK` lines validate the emitted LLVM IR. The crate is built as a library so exported symbols are available for IR matching.
