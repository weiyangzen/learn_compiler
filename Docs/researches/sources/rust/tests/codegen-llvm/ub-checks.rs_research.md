# Research: sources/rust/tests/codegen-llvm/ub-checks.rs

## Purpose
This Rust compiler `codegen-llvm` test exercises LLVM codegen regression coverage. It compiles a small library and uses LLVM IR `CHECK` assertions to pin the expected lowering for exported or test-facing routines such as `slice_get_unchecked`; the file contains 1 FileCheck assertion lines centered on `@slice_get_unchecked(`.

## Important APIs/Data Structures
- Named functions: `slice_get_unchecked`.
- Exported `#[no_mangle]` entry points: `slice_get_unchecked`.
- Types, aliases, traits, or unions defined locally: No named items beyond the crate-level test harness.
- Intrinsic or LLVM names referenced: `llvm.assume`.

## Control Flow
The file exposes focused entry points through `slice_get_unchecked`. These routines keep the Rust surface small so the generated LLVM IR can be matched directly.

## Dependencies
- Direct imports: `std::ops::Range`.
- Path modules: No `#[path]` helper modules.
- External/test harness dependencies: Rust compiletest `codegen-llvm` FileCheck harness.

## Integration Points
This report belongs to the `codegen-llvm` test surface. The file integrates with compiletest through `//@` directives and with LLVM FileCheck through `// CHECK` comments; downstream compiler work should treat its expected IR as a regression contract for the specific optimization, ABI, intrinsic, or metadata behavior under test. The most visible integration assertions mention `@slice_get_unchecked(`.

## Risks
unsafe operations are deliberate but make UB-sensitive optimizer assumptions part of the test.

## Test/Build Signals
Compiletest directives: `revisions: DEBUG NOCHECKS`; `[NOCHECKS] compile-flags: -Zub-checks=no`; `compile-flags: -Copt-level=3 -Cdebug-assertions=yes`. FileCheck signal: 1 `CHECK` lines validate the emitted LLVM IR. The crate is built as a library so exported symbols are available for IR matching.
