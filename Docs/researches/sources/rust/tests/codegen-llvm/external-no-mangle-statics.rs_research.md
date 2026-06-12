# Research: sources/rust/tests/codegen-llvm/external-no-mangle-statics.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for constant emission and optimization, symbol visibility and linkage. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior. The file comments call out: `#[no_mangle]`d static variables always have external linkage, i.e., no `internal` in their definitions

## Important APIs/data structures
- Compiletest directives: `revisions: lib staticlib`, `ignore-emscripten default visibility is hidden`, `compile-flags: -Copt-level=3`, `[lib] compile-flags: --crate-type lib`, `[staticlib] compile-flags: --crate-type staticlib`.
- Declared Rust items: function `x`, constant/static `A`, constant/static `mut`, constant/static `C`, constant/static `E`, constant/static `G`, constant/static `HIDDEN`, constant/static `I`, constant/static `K`, constant/static `M`, constant/static `O`.

## Control flow
- Exported/stable names anchor FileCheck labels to specific generated LLVM functions or globals.

## Dependencies
- Uses the normal Rust test environment unless compile flags or attributes narrow it.
- Compiletest target/needs gates restrict execution to builders with the required architecture, ABI, features, or runtime support.
- Rustc codegen flags deliberately control optimization, debug info, target features, linker model, or codegen units.

## Integration points
- Integrated through Rust compiletest as a `tests/codegen-llvm` case: rustc emits LLVM IR and FileCheck consumes the `// CHECK` annotations.
- The file contains 16 FileCheck assertion line(s), making comments an executable part of the test contract.
- Stable symbol names connect Rust items to expected LLVM labels and declarations.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.
- Optimized IR expectations can shift when LLVM changes combining, attribute inference, or dead-code elimination.
- Target gates must stay aligned with ABI assumptions in the `CHECK` lines to avoid unrelated builder failures.

## Test/build signals
- Compiletest metadata: revisions: lib staticlib; ignore-emscripten default visibility is hidden; compile-flags: -Copt-level=3; [lib] compile-flags: --crate-type lib; [staticlib] compile-flags: --crate-type staticlib.
- Representative FileCheck signals: `@A = {{(dso_local )?}}local_unnamed_addr constant`; `@B = {{(dso_local )?}}local_unnamed_addr global`; `@C = {{(dso_local )?}}local_unnamed_addr constant`; `@D = {{(dso_local )?}}local_unnamed_addr global`; `@E = {{(dso_local )?}}local_unnamed_addr constant`.
- Source size: 77 line(s); report generated for work item `group_007209` using only the listed source file.
