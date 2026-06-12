# Research: sources/rust/tests/codegen-llvm/debug-alignment.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for debug information emission. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior. The file comments call out: Verifies that DWARF alignment is specified properly.

## Important APIs/data structures
- Compiletest directives: `compile-flags: -C debuginfo=2`.
- Crate attributes: `crate_type = "lib"`.
- Declared Rust items: constant/static `A`.

## Control flow
- The test is mostly straight-line declarations and assertions; control flow is observed through the emitted LLVM IR patterns.

## Dependencies
- Uses the normal Rust test environment unless compile flags or attributes narrow it.
- Rustc codegen flags deliberately control optimization, debug info, target features, linker model, or codegen units.

## Integration points
- Integrated through Rust compiletest as a `tests/codegen-llvm` case: rustc emits LLVM IR and FileCheck consumes the `// CHECK` annotations.
- The file contains 2 FileCheck assertion line(s), making comments an executable part of the test contract.
- Explicit crate type selection affects linkage, visibility, metadata emission, or symbol export behavior.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.
- Debug metadata tests are brittle across DWARF/CodeView schema changes, LLVM metadata representation, and platform defaults.

## Test/build signals
- Compiletest metadata: compile-flags: -C debuginfo=2.
- Representative FileCheck signals: `!DIGlobalVariable`.
- Source size: 8 line(s); report generated for work item `group_007209` using only the listed source file.
