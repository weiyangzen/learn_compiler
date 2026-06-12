# Research: sources/rust/tests/codegen-llvm/debug-fndef-size.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for debug information emission. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior. The file comments call out: Verify that `i32::cmp` FnDef type is declared with a size of 0 and an alignment of 8 bits (1 byte) in LLVM debuginfo.

## Important APIs/data structures
- Compiletest directives: `compile-flags: -Copt-level=3 -g -Cno-prepopulate-passes`, `ignore-msvc the types are mangled differently`.
- Use declarations and external crate links: `use std::cmp::Ordering`.
- Declared Rust items: function `foo`, function `main`.

## Control flow
- A `main` function forces construction or use of the values whose IR/debug metadata is under test.

## Dependencies
- Uses the normal Rust test environment unless compile flags or attributes narrow it.
- References `std` helpers such as `black_box`, panic, allocation, or formatting support depending on the file.
- Compiletest target/needs gates restrict execution to builders with the required architecture, ABI, features, or runtime support.
- Rustc codegen flags deliberately control optimization, debug info, target features, linker model, or codegen units.

## Integration points
- Integrated through Rust compiletest as a `tests/codegen-llvm` case: rustc emits LLVM IR and FileCheck consumes the `// CHECK` annotations.
- The file contains 4 FileCheck assertion line(s), making comments an executable part of the test contract.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.
- Unoptimized lowering expectations can be brittle because they observe rustc/LLVM before cleanup passes normalize IR.
- Optimized IR expectations can shift when LLVM changes combining, attribute inference, or dead-code elimination.
- Debug metadata tests are brittle across DWARF/CodeView schema changes, LLVM metadata representation, and platform defaults.
- Target gates must stay aligned with ABI assumptions in the `CHECK` lines to avoid unrelated builder failures.

## Test/build signals
- Compiletest metadata: compile-flags: -Copt-level=3 -g -Cno-prepopulate-passes; ignore-msvc the types are mangled differently.
- Representative FileCheck signals: `dbg{{.}}declare({{(metadata )?}}ptr %compare.dbg.spill, {{(metadata )?}}![[VAR:.*]], {{(metadata )?}}!DIExpres...`; `![[TYPE:.*]] = !DIDerivedType(tag: DW_TAG_pointer_type, name: "fn(&i32, &i32) -> core::cmp::Ordering", baseTyp...`; `![[VAR]] = !DILocalVariable(name: "compare", scope: !{{.*}}, file: !{{.*}}, line: {{.*}}, type: ![[TYPE]], ali...`.
- Source size: 20 line(s); report generated for work item `group_007209` using only the listed source file.
