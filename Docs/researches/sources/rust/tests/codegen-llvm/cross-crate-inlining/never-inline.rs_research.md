# Research: sources/rust/tests/codegen-llvm/cross-crate-inlining/never-inline.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for inlining/linkage behavior, symbol visibility and linkage. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior. The file comments call out: Check that we do not inline a cross-crate call, even though it is a leaf

## Important APIs/data structures
- Compiletest directives: `compile-flags: -Copt-level=3`, `aux-build:never.rs`.
- Crate attributes: `crate_type = "lib"`.
- Use declarations and external crate links: `extern crate never`.
- Declared Rust items: function `outer`.

## Control flow
- Exported/stable names anchor FileCheck labels to specific generated LLVM functions or globals.

## Dependencies
- Uses the normal Rust test environment unless compile flags or attributes narrow it.
- Participates in an auxiliary-crate scenario; sibling files and `aux-build` directives define the cross-crate inputs.
- Rustc codegen flags deliberately control optimization, debug info, target features, linker model, or codegen units.

## Integration points
- Integrated through Rust compiletest as a `tests/codegen-llvm` case: rustc emits LLVM IR and FileCheck consumes the `// CHECK` annotations.
- The file contains 1 FileCheck assertion line(s), making comments an executable part of the test contract.
- Explicit crate type selection affects linkage, visibility, metadata emission, or symbol export behavior.
- Stable symbol names connect Rust items to expected LLVM labels and declarations.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.
- Optimized IR expectations can shift when LLVM changes combining, attribute inference, or dead-code elimination.

## Test/build signals
- Compiletest metadata: compile-flags: -Copt-level=3; aux-build:never.rs.
- Representative FileCheck signals: `call {{.*}}leaf_fn`.
- Source size: 13 line(s); report generated for work item `group_007209` using only the listed source file.
