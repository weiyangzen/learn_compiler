# Research: sources/rust/tests/codegen-llvm/debuginfo-cyclic-structure.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for FFI attributes and ABI lowering, debug information emission, symbol visibility and linkage. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior. The file comments call out: Check that debug information exists for structures containing loops (cyclic references). Previously it may incorrectly prune member information during recursive type inference check.

## Important APIs/data structures
- Compiletest directives: `compile-flags:-g -Copt-level=0 -C panic=abort`.
- Crate attributes: `crate_type = "lib"`.
- Use declarations and external crate links: `use std::mem::MaybeUninit`, `use std::sync::Arc`.
- Declared Rust items: function `test`, struct `Inner`, struct `Shared`, struct `Handle`, struct `Core`.
- Notable operations exercised: `black_box`.

## Control flow
- Exported/stable names anchor FileCheck labels to specific generated LLVM functions or globals.
- ABI-facing declarations or definitions exercise rustc lowering across foreign or explicit calling conventions.

## Dependencies
- Uses the normal Rust test environment unless compile flags or attributes narrow it.
- References `std` helpers such as `black_box`, panic, allocation, or formatting support depending on the file.
- Rustc codegen flags deliberately control optimization, debug info, target features, linker model, or codegen units.

## Integration points
- Integrated through Rust compiletest as a `tests/codegen-llvm` case: rustc emits LLVM IR and FileCheck consumes the `// CHECK` annotations.
- The file contains 3 FileCheck assertion line(s), making comments an executable part of the test contract.
- Explicit crate type selection affects linkage, visibility, metadata emission, or symbol export behavior.
- Stable symbol names connect Rust items to expected LLVM labels and declarations.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.
- Unoptimized lowering expectations can be brittle because they observe rustc/LLVM before cleanup passes normalize IR.
- Debug metadata tests are brittle across DWARF/CodeView schema changes, LLVM metadata representation, and platform defaults.
- Unsafe and FFI constructs intentionally rely on exact ABI and validity assumptions.

## Test/build signals
- Compiletest metadata: compile-flags:-g -Copt-level=0 -C panic=abort.
- Representative FileCheck signals: `!DICompositeType(tag: DW_TAG_structure_type, name: "Arc<debuginfo_cyclic_structure::Inner<alloc::sync::Arc<deb...`.
- Source size: 32 line(s); report generated for work item `group_007209` using only the listed source file.
