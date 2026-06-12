# Research: sources/rust/tests/codegen-llvm/stack-probes-inline.rs

## Purpose
This Rust compiler `codegen-llvm` test exercises LLVM codegen regression coverage. It compiles a small library and uses LLVM IR `CHECK` assertions to pin the expected lowering for exported or test-facing routines such as `foo`; the file contains 2 FileCheck assertion lines centered on `CHECK: attributes #0 = { {{.*}}"probe-stack"="inline-asm"{{.*}} }`.

## Important APIs/Data Structures
- Named functions: `foo`.
- Exported `#[no_mangle]` entry points: `foo`.
- Types, aliases, traits, or unions defined locally: No named items beyond the crate-level test harness.

## Control Flow
The file exposes focused entry points through `foo`. These routines keep the Rust surface small so the generated LLVM IR can be matched directly.

## Dependencies
- Direct imports: `minicore::*`.
- Path modules: No `#[path]` helper modules.
- External/test harness dependencies: Rust compiletest `codegen-llvm` FileCheck harness; AArch64 target support.

## Integration Points
This report belongs to the `codegen-llvm` test surface. The file integrates with compiletest through `//@` directives and with LLVM FileCheck through `// CHECK` comments; downstream compiler work should treat its expected IR as a regression contract for the specific optimization, ABI, intrinsic, or metadata behavior under test. The most visible integration assertions mention `CHECK: attributes #0 = { {{.*}}"probe-stack"="inline-asm"{{.*}} }`.

## Risks
target-gated directives are part of the contract and can hide regressions if relaxed accidentally.

## Test/Build Signals
Compiletest directives: `add-minicore`; `compile-flags: -C no-prepopulate-passes`; `revisions: aarch64 powerpc powerpc64 powerpc64le s390x i686 x86_64`; `[aarch64] compile-flags: --target aarch64-unknown-linux-gnu`; `[aarch64] needs-llvm-components: aarch64`; `[powerpc] compile-flags: --target powerpc-unknown-linux-gnu`; `[powerpc] needs-llvm-components: powerpc`; `[powerpc64] compile-flags: --target powerpc64-unknown-linux-gnu`; plus 9 more. Nightly features enabled: `no_core`, `lang_items`. FileCheck signal: 2 `CHECK` lines validate the emitted LLVM IR.
