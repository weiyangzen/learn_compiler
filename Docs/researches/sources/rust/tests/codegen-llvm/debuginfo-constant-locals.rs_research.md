# Research: sources/rust/tests/codegen-llvm/debuginfo-constant-locals.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for debug information emission, inlining/linkage behavior, constant emission and optimization, symbol visibility and linkage. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior. The file comments call out: Check that simple constant values are preserved in debuginfo across both MIR opts and LLVM opts

## Important APIs/data structures
- Compiletest directives: `compile-flags: -g -Copt-level=3`.
- Crate attributes: `crate_type = "lib"`.
- Declared Rust items: function `check_it`, function `foo`.

## Control flow
- Exported/stable names anchor FileCheck labels to specific generated LLVM functions or globals.
- `CHECK-LABEL` regions define the expected instruction sequence or metadata around individual functions.

## Dependencies
- Uses the normal Rust test environment unless compile flags or attributes narrow it.
- References `std` helpers such as `black_box`, panic, allocation, or formatting support depending on the file.
- Rustc codegen flags deliberately control optimization, debug info, target features, linker model, or codegen units.

## Integration points
- Integrated through Rust compiletest as a `tests/codegen-llvm` case: rustc emits LLVM IR and FileCheck consumes the `// CHECK` annotations.
- The file contains 7 FileCheck assertion line(s), making comments an executable part of the test contract.
- Explicit crate type selection affects linkage, visibility, metadata emission, or symbol export behavior.
- Stable symbol names connect Rust items to expected LLVM labels and declarations.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.
- Optimized IR expectations can shift when LLVM changes combining, attribute inference, or dead-code elimination.
- Debug metadata tests are brittle across DWARF/CodeView schema changes, LLVM metadata representation, and platform defaults.

## Test/build signals
- Compiletest metadata: compile-flags: -g -Copt-level=3.
- Representative FileCheck signals: `@check_it`; `dbg{{.}}value({{(metadata )?}}i32 1, {{(metadata )?}}![[a_metadata:[0-9]+]], {{(metadata )?}}!DIExpression()`; `dbg{{.}}value({{(metadata )?}}i32 42, {{(metadata )?}}![[b_metadata:[0-9]+]], {{(metadata )?}}!DIExpression()`; `![[a_metadata]] = !DILocalVariable(name: "a"`; `![[b_metadata]] = !DILocalVariable(name: "b"`.
- Source size: 28 line(s); report generated for work item `group_007209` using only the listed source file.
