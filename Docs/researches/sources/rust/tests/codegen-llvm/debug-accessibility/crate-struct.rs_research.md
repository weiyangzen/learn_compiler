# Research: sources/rust/tests/codegen-llvm/debug-accessibility/crate-struct.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for debug information emission. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior. The file comments call out: Checks that visibility information is present in the debuginfo for crate-visibility structs.

## Important APIs/data structures
- Compiletest directives: `compile-flags: -C debuginfo=2`.
- Crate attributes: `allow(dead_code)`.
- Use declarations and external crate links: `use std::hint::black_box`.
- Declared Rust items: function `use_everything`, function `main`.
- Notable operations exercised: `black_box`.

## Control flow
- A `main` function forces construction or use of the values whose IR/debug metadata is under test.

## Dependencies
- Uses the normal Rust test environment unless compile flags or attributes narrow it.
- References `std` helpers such as `black_box`, panic, allocation, or formatting support depending on the file.
- Rustc codegen flags deliberately control optimization, debug info, target features, linker model, or codegen units.

## Integration points
- Integrated through Rust compiletest as a `tests/codegen-llvm` case: rustc emits LLVM IR and FileCheck consumes the `// CHECK` annotations.
- The file contains 1 FileCheck assertion line(s), making comments an executable part of the test contract.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.
- Debug metadata tests are brittle across DWARF/CodeView schema changes, LLVM metadata representation, and platform defaults.

## Test/build signals
- Compiletest metadata: compile-flags: -C debuginfo=2.
- Representative FileCheck signals: `{{!.*}} = !DICompositeType(tag: DW_TAG_structure_type, name: "CrateFooStruct"{{.*}}flags: DIFlagProtected{{.*}...`.
- Source size: 23 line(s); report generated for work item `group_007209` using only the listed source file.
