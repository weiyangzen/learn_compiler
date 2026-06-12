# Research: sources/rust/tests/codegen-llvm/tied-features-strength.rs

## Purpose
This Rust compiler `codegen-llvm` test exercises target CPU/feature attribute propagation coverage. It compiles a small library and uses LLVM IR `CHECK` assertions to pin the expected lowering for exported or test-facing routines such as `test`.

## Important APIs/Data Structures
- Named functions: `test`.
- Exported `#[no_mangle]` entry points: No named items beyond the crate-level test harness.
- Types, aliases, traits, or unions defined locally: No named items beyond the crate-level test harness.

## Control Flow
The file exposes focused entry points through `test`. These routines keep the Rust surface small so the generated LLVM IR can be matched directly.

## Dependencies
- Direct imports: `minicore::*`.
- Path modules: No `#[path]` helper modules.
- External/test harness dependencies: Rust compiletest `codegen-llvm` FileCheck harness; AArch64 target support; AArch64 SVE target features and LLVM scalable-vector types.

## Integration Points
This report belongs to the `codegen-llvm` test surface. The file integrates with compiletest through `//@` directives and with LLVM FileCheck through `// CHECK` comments; downstream compiler work should treat its expected IR as a regression contract for the specific optimization, ABI, intrinsic, or metadata behavior under test.

## Risks
target-gated directives are part of the contract and can hide regressions if relaxed accidentally.

## Test/Build Signals
Compiletest directives: `add-minicore`; `revisions: ENABLE_SVE DISABLE_SVE DISABLE_NEON ENABLE_NEON`; `compile-flags: --crate-type=rlib --target=aarch64-unknown-linux-gnu`; `needs-llvm-components: aarch64`; `[ENABLE_SVE] compile-flags: -C target-feature=+sve -Copt-level=0`; `[DISABLE_SVE] compile-flags: -C target-feature=-sve -Copt-level=0`; `[DISABLE_NEON] compile-flags: -C target-feature=-neon -Copt-level=0`; `[ENABLE_NEON] compile-flags: -C target-feature=+neon -Copt-level=0`. Nightly features enabled: `no_core`, `lang_items`. FileCheck signal: this file relies on compile success or absence-oriented directives more than dense CHECK lines.
