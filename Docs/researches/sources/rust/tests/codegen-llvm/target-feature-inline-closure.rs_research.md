# Research: sources/rust/tests/codegen-llvm/target-feature-inline-closure.rs

## Purpose
This Rust compiler `codegen-llvm` test exercises target CPU/feature attribute propagation coverage. It compiles a small library and uses LLVM IR `CHECK` assertions to pin the expected lowering for exported or test-facing routines such as `with_avx`, `without_avx`; the file contains 4 FileCheck assertion lines centered on `@with_avx`, `@without_avx`.

## Important APIs/Data Structures
- Named functions: `with_avx`, `without_avx`.
- Exported `#[no_mangle]` entry points: `with_avx`, `without_avx`.
- Types, aliases, traits, or unions defined locally: No named items beyond the crate-level test harness.

## Control Flow
The file exposes focused entry points through `with_avx`, `without_avx`. These routines keep the Rust surface small so the generated LLVM IR can be matched directly.

## Dependencies
- Direct imports: `std::arch::x86_64::*`.
- Path modules: No `#[path]` helper modules.
- External/test harness dependencies: Rust compiletest `codegen-llvm` FileCheck harness.

## Integration Points
This report belongs to the `codegen-llvm` test surface. The file integrates with compiletest through `//@` directives and with LLVM FileCheck through `// CHECK` comments; downstream compiler work should treat its expected IR as a regression contract for the specific optimization, ABI, intrinsic, or metadata behavior under test. The most visible integration assertions mention `@with_avx`, `@without_avx`.

## Risks
negative FileCheck assertions can become brittle when unrelated IR scheduling or helper calls change; target-gated directives are part of the contract and can hide regressions if relaxed accidentally; unsafe operations are deliberate but make UB-sensitive optimizer assumptions part of the test.

## Test/Build Signals
Compiletest directives: `only-x86_64`; `compile-flags: -Copt-level=3 -Ctarget-cpu=x86-64`. FileCheck signal: 4 `CHECK` lines validate the emitted LLVM IR. The crate is built as a library so exported symbols are available for IR matching.
