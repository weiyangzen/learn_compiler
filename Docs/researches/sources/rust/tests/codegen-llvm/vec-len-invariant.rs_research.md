# Research: sources/rust/tests/codegen-llvm/vec-len-invariant.rs

## Purpose
This Rust compiler `codegen-llvm` test exercises Vec and VecDeque allocation, iteration, and bounds-codegen coverage. It compiles a small library and uses LLVM IR `CHECK` assertions to pin the expected lowering for exported or test-facing routines such as `should_load_once`; the file contains 5 FileCheck assertion lines centered on `@should_load_once`, `{{.*}}grow_one`.

## Important APIs/Data Structures
- Named functions: `should_load_once`.
- Exported `#[no_mangle]` entry points: `should_load_once`.
- Types, aliases, traits, or unions defined locally: No named items beyond the crate-level test harness.

## Control Flow
The test drives a compact Vec or VecDeque operation sequence and checks whether allocation, reserve, iteration, drop, or panic paths are preserved, removed, or annotated as expected.

## Dependencies
- Direct imports: No direct `use` imports.
- Path modules: No `#[path]` helper modules.
- External/test harness dependencies: Rust compiletest `codegen-llvm` FileCheck harness.

## Integration Points
This report belongs to the `codegen-llvm` test surface. The file integrates with compiletest through `//@` directives and with LLVM FileCheck through `// CHECK` comments; downstream compiler work should treat its expected IR as a regression contract for the specific optimization, ABI, intrinsic, or metadata behavior under test. The most visible integration assertions mention `@should_load_once`, `{{.*}}grow_one`.

## Risks
negative FileCheck assertions can become brittle when unrelated IR scheduling or helper calls change; target-gated directives are part of the contract and can hide regressions if relaxed accidentally.

## Test/Build Signals
Compiletest directives: `compile-flags: -Copt-level=3`; `only-64bit`. FileCheck signal: 5 `CHECK` lines validate the emitted LLVM IR. The crate is built as a library so exported symbols are available for IR matching.
