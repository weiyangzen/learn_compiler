# Research: sources/rust/tests/codegen-llvm/tune-cpu-on-functions.rs

## Purpose
This Rust compiler `codegen-llvm` test exercises target CPU/feature attribute propagation coverage. It compiles a small library and uses LLVM IR `CHECK` assertions to pin the expected lowering for exported or test-facing routines such as `exported`; the file contains 5 FileCheck assertion lines centered on `define {{.*}} @exported() {{.*}} #0`, `; tune_cpu_on_functions::not_exported`, `CHECK: attributes #0 = {{.*}} "tune-cpu"="{{.*}}"`.

## Important APIs/Data Structures
- Named functions: `exported`, `not_exported`.
- Exported `#[no_mangle]` entry points: `exported`.
- Types, aliases, traits, or unions defined locally: No named items beyond the crate-level test harness.

## Control Flow
The file exposes focused entry points through `exported`. These routines keep the Rust surface small so the generated LLVM IR can be matched directly.

## Dependencies
- Direct imports: No direct `use` imports.
- Path modules: No `#[path]` helper modules.
- External/test harness dependencies: Rust compiletest `codegen-llvm` FileCheck harness; panic-abort compilation mode.

## Integration Points
This report belongs to the `codegen-llvm` test surface. The file integrates with compiletest through `//@` directives and with LLVM FileCheck through `// CHECK` comments; downstream compiler work should treat its expected IR as a regression contract for the specific optimization, ABI, intrinsic, or metadata behavior under test. The most visible integration assertions mention `define {{.*}} @exported() {{.*}} #0`, `; tune_cpu_on_functions::not_exported`, `CHECK: attributes #0 = {{.*}} "tune-cpu"="{{.*}}"`.

## Risks
the main maintenance risk is accidental codegen drift from optimizer, ABI, or library implementation changes.

## Test/Build Signals
Compiletest directives: `no-prefer-dynamic`; `compile-flags: -C no-prepopulate-passes -C panic=abort -C linker-plugin-lto -Cpasses=name-anon-globals -Z tune-cpu=generic -Copt-level=0`. FileCheck signal: 5 `CHECK` lines validate the emitted LLVM IR.
