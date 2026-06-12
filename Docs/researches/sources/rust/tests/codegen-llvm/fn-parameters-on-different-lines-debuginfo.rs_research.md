# Research: sources/rust/tests/codegen-llvm/fn-parameters-on-different-lines-debuginfo.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for debug information emission. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior. The file comments call out: ! Make sure that line debuginfo of function parameters are correct even if ! they are not on the same line. Regression test for <https://github.com/rust-lang/rust/issues/45010>.

## Important APIs/data structures
- Compiletest directives: `compile-flags: -g -Copt-level=0`.
- Declared Rust items: function `foo`, function `main`.

## Control flow
- A `main` function forces construction or use of the values whose IR/debug metadata is under test.

## Dependencies
- Uses the normal Rust test environment unless compile flags or attributes narrow it.
- Rustc codegen flags deliberately control optimization, debug info, target features, linker model, or codegen units.

## Integration points
- Integrated through Rust compiletest as a `tests/codegen-llvm` case: rustc emits LLVM IR and FileCheck consumes the `// CHECK` annotations.
- The file contains 4 FileCheck assertion line(s), making comments an executable part of the test contract.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.
- Unoptimized lowering expectations can be brittle because they observe rustc/LLVM before cleanup passes normalize IR.
- Debug metadata tests are brittle across DWARF/CodeView schema changes, LLVM metadata representation, and platform defaults.

## Test/build signals
- Compiletest metadata: compile-flags: -g -Copt-level=0.
- Representative FileCheck signals: `!DILocalVariable(name: "x_parameter_not_in_std", arg: 1,`; `!DILocalVariable(name: "y_parameter_not_in_std", arg: 2,`.
- Source size: 22 line(s); report generated for work item `group_007209` using only the listed source file.
