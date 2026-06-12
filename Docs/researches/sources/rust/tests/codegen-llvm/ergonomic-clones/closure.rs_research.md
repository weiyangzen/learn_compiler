# Research: sources/rust/tests/codegen-llvm/ergonomic-clones/closure.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for Clone/Copy codegen. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior.

## Important APIs/data structures
- Compiletest directives: `compile-flags: -C no-prepopulate-passes -Copt-level=0 -Zmir-opt-level=0`.
- Crate attributes: `crate_type = "lib"`, `feature(ergonomic_clones)`, `allow(incomplete_features)`.
- Use declarations and external crate links: `use std::clone::UseCloned`.
- Declared Rust items: function `ergonomic_clone_closure_move`, function `ergonomic_clone_closure_use_cloned`, function `ergonomic_clone_closure_copy`, function `ergonomic_clone_closure_use_cloned_generics`, struct `Foo`, impl `UseCloned for Foo`.

## Control flow
- Loops or repeated operations are present to make the intended lowering visible.

## Dependencies
- Uses the normal Rust test environment unless compile flags or attributes narrow it.
- References `std` helpers such as `black_box`, panic, allocation, or formatting support depending on the file.
- Rustc codegen flags deliberately control optimization, debug info, target features, linker model, or codegen units.

## Integration points
- Integrated through Rust compiletest as a `tests/codegen-llvm` case: rustc emits LLVM IR and FileCheck consumes the `// CHECK` annotations.
- The file contains 7 FileCheck assertion line(s), making comments an executable part of the test contract.
- Explicit crate type selection affects linkage, visibility, metadata emission, or symbol export behavior.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.
- Unoptimized lowering expectations can be brittle because they observe rustc/LLVM before cleanup passes normalize IR.

## Test/build signals
- Compiletest metadata: compile-flags: -C no-prepopulate-passes -Copt-level=0 -Zmir-opt-level=0.
- Representative FileCheck signals: `; call core::clone::impls::<impl core::clone::Clone for String>::clone`; `; call <closure::Foo as core::clone::Clone>::clone`; `; call <closure::Foo as core::clone::Clone>::clone`; `; call core::clone::impls::<impl core::clone::Clone for i32>::clone`; `; call core::clone::impls::<impl core::clone::Clone for i32>::clone`.
- Source size: 54 line(s); report generated for work item `group_007209` using only the listed source file.
