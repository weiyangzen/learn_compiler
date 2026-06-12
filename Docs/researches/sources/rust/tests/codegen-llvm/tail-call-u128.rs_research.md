# Research: sources/rust/tests/codegen-llvm/tail-call-u128.rs

## Purpose
This Rust compiler `codegen-llvm` test exercises LLVM codegen regression coverage. It compiles a small library and uses LLVM IR `CHECK` assertions to pin the expected lowering for exported or test-facing routines such as `foo`, `bar`.

## Important APIs/Data Structures
- Named functions: `foo`, `bar`.
- Exported `#[no_mangle]` entry points: No named items beyond the crate-level test harness.
- Types, aliases, traits, or unions defined locally: No named items beyond the crate-level test harness.

## Control Flow
The file exposes focused entry points through `foo`, `bar`. These routines keep the Rust surface small so the generated LLVM IR can be matched directly.

## Dependencies
- Direct imports: `minicore::*`.
- Path modules: No `#[path]` helper modules.
- External/test harness dependencies: Rust compiletest `codegen-llvm` FileCheck harness; Windows/MSVC target-specific LLVM lowering.

## Integration Points
This report belongs to the `codegen-llvm` test surface. The file integrates with compiletest through `//@` directives and with LLVM FileCheck through `// CHECK` comments; downstream compiler work should treat its expected IR as a regression contract for the specific optimization, ABI, intrinsic, or metadata behavior under test.

## Risks
LLVM-version-specific spellings must stay synchronized with upstream intrinsic signatures; target-gated directives are part of the contract and can hide regressions if relaxed accidentally; unsafe operations are deliberate but make UB-sensitive optimizer assumptions part of the test.

## Test/Build Signals
Compiletest directives: `add-minicore`; `revisions: win linux`; `min-llvm-version: 22`; `compile-flags: -Copt-level=3`; `[linux] compile-flags: --target x86_64-unknown-linux-gnu`; `[linux] needs-llvm-components: x86`; `[win] compile-flags: --target x86_64-pc-windows-msvc`; `[win] needs-llvm-components: x86`. Nightly features enabled: `no_core`, `lang_items`, `explicit_tail_calls`. FileCheck signal: this file relies on compile success or absence-oriented directives more than dense CHECK lines. The crate is built as a library so exported symbols are available for IR matching.
