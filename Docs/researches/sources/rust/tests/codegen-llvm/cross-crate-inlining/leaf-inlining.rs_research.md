# Research: sources/rust/tests/codegen-llvm/cross-crate-inlining/leaf-inlining.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for inlining/linkage behavior, symbol visibility and linkage. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior. The file comments call out: Check that we inline a leaf cross-crate call Check that we do not inline a non-leaf cross-crate call

## Important APIs/data structures
- Compiletest directives: `compile-flags: -Copt-level=3 -Zcross-crate-inline-threshold=yes`, `aux-build:leaf.rs`.
- Crate attributes: `crate_type = "lib"`.
- Use declarations and external crate links: `extern crate leaf`.
- Declared Rust items: function `leaf_outer`, function `stem_outer`, function `leaf_with_intrinsic_outer`, function `leaf_with_assert`.

## Control flow
- Exported/stable names anchor FileCheck labels to specific generated LLVM functions or globals.

## Dependencies
- Uses the normal Rust test environment unless compile flags or attributes narrow it.
- Participates in an auxiliary-crate scenario; sibling files and `aux-build` directives define the cross-crate inputs.
- Rustc codegen flags deliberately control optimization, debug info, target features, linker model, or codegen units.

## Integration points
- Integrated through Rust compiletest as a `tests/codegen-llvm` case: rustc emits LLVM IR and FileCheck consumes the `// CHECK` annotations.
- The file contains 6 FileCheck assertion line(s), making comments an executable part of the test contract.
- Explicit crate type selection affects linkage, visibility, metadata emission, or symbol export behavior.
- Stable symbol names connect Rust items to expected LLVM labels and declarations.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.
- Optimized IR expectations can shift when LLVM changes combining, attribute inference, or dead-code elimination.

## Test/build signals
- Compiletest metadata: compile-flags: -Copt-level=3 -Zcross-crate-inline-threshold=yes; aux-build:leaf.rs.
- Representative FileCheck signals: `call {{.*}}leaf_fn`; `call {{.*}}stem_fn`; `call {{.*}}leaf_with_intrinsic`; `call {{.*}}leaf_with_assert`; `call {{.*}}leaf_with_assert`.
- Source size: 36 line(s); report generated for work item `group_007209` using only the listed source file.
