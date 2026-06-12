# Research: sources/rust/tests/codegen-llvm/target-feature-overrides.rs

## Purpose
This Rust compiler `codegen-llvm` test exercises target CPU/feature attribute propagation coverage. It compiles a small library and uses LLVM IR `CHECK` assertions to pin the expected lowering for exported or test-facing routines such as `apple`, `banana`; the file contains 7 FileCheck assertion lines centered on `@apple()`, `@banana()`, `CHECK: attributes [[APPLEATTRS]]`, `CHECK: attributes [[BANANAATTRS]]`.

## Important APIs/Data Structures
- Named functions: `peach`, `apple`, `banana`.
- Exported `#[no_mangle]` entry points: `apple`, `banana`.
- Types, aliases, traits, or unions defined locally: No named items beyond the crate-level test harness.

## Control Flow
The file exposes focused entry points through `apple`, `banana`. These routines keep the Rust surface small so the generated LLVM IR can be matched directly.

## Dependencies
- Direct imports: `minicore::*`.
- Path modules: No `#[path]` helper modules.
- External/test harness dependencies: Rust compiletest `codegen-llvm` FileCheck harness.

## Integration Points
This report belongs to the `codegen-llvm` test surface. The file integrates with compiletest through `//@` directives and with LLVM FileCheck through `// CHECK` comments; downstream compiler work should treat its expected IR as a regression contract for the specific optimization, ABI, intrinsic, or metadata behavior under test. The most visible integration assertions mention `@apple()`, `@banana()`, `CHECK: attributes [[APPLEATTRS]]`, `CHECK: attributes [[BANANAATTRS]]`.

## Risks
target-gated directives are part of the contract and can hide regressions if relaxed accidentally; unsafe operations are deliberate but make UB-sensitive optimizer assumptions part of the test.

## Test/Build Signals
Compiletest directives: `add-minicore`; `revisions: COMPAT INCOMPAT`; `needs-llvm-components: x86`; `compile-flags: --target=x86_64-unknown-linux-gnu -Copt-level=3`; `[COMPAT] compile-flags: -Ctarget-feature=+avx2`; `[INCOMPAT] compile-flags: -Ctarget-feature=-avx2,-avx`. Nightly features enabled: `no_core`, `lang_items`. FileCheck signal: 7 `CHECK` lines validate the emitted LLVM IR. The crate is built as a library so exported symbols are available for IR matching.
