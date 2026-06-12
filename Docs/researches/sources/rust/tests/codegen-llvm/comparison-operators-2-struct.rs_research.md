# Research: sources/rust/tests/codegen-llvm/comparison-operators-2-struct.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for symbol visibility and linkage. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior. The file comments call out: The `derive(PartialOrd)` for a 2-field type doesn't override `lt`/`le`/`gt`/`ge`. This double-checks that the `Option<Ordering>` intermediate values used in the operators for such a type all optimize away.

## Important APIs/data structures
- Compiletest directives: `compile-flags: -C opt-level=1`.
- Crate attributes: `crate_type = "lib"`.
- Use declarations and external crate links: `use std::cmp::Ordering`.
- Declared Rust items: function `check_lt`, function `check_le`, function `check_gt`, function `check_ge`, struct `Foo`.

## Control flow
- Exported/stable names anchor FileCheck labels to specific generated LLVM functions or globals.
- `CHECK-LABEL` regions define the expected instruction sequence or metadata around individual functions.

## Dependencies
- Uses the normal Rust test environment unless compile flags or attributes narrow it.
- References `std` helpers such as `black_box`, panic, allocation, or formatting support depending on the file.
- Rustc codegen flags deliberately control optimization, debug info, target features, linker model, or codegen units.

## Integration points
- Integrated through Rust compiletest as a `tests/codegen-llvm` case: rustc emits LLVM IR and FileCheck consumes the `// CHECK` annotations.
- The file contains 28 FileCheck assertion line(s), making comments an executable part of the test contract.
- Explicit crate type selection affects linkage, visibility, metadata emission, or symbol export behavior.
- Stable symbol names connect Rust items to expected LLVM labels and declarations.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.
- Optimized IR expectations can shift when LLVM changes combining, attribute inference, or dead-code elimination.

## Test/build signals
- Compiletest metadata: compile-flags: -C opt-level=1.
- Representative FileCheck signals: `@check_lt(`; `%[[EQ:.+]] = icmp eq i32 %[[A0]], %[[B0]]`; `%[[R0:.+]] = icmp slt i32 %[[A0]], %[[B0]]`; `%[[R1:.+]] = icmp ult i32 %[[A1]], %[[B1]]`; `%[[R:.+]] = select i1 %[[EQ]], i1 %[[R1]], i1 %[[R0]]`.
- Source size: 60 line(s); report generated for work item `group_007209` using only the listed source file.
