# Research: sources/rust/tests/codegen-llvm/debuginfo-proc-macro/mir_inlined_twice_var_locs.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for debug information emission, inlining/linkage behavior. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior. The file comments call out: MSVC is different because of the individual allocas. Find both dbg_declares. These will proceed the variable metadata, of course, so we're looking backwards.

## Important APIs/data structures
- Compiletest directives: `compile-flags: -Cdebuginfo=2 -Copt-level=0 -Zmir-enable-passes=+Inline`, `ignore-msvc`, `proc-macro: macro_def.rs`.
- Use declarations and external crate links: `extern crate macro_def`, `use std::env`.
- Declared Rust items: function `square`, function `main`.

## Control flow
- A `main` function forces construction or use of the values whose IR/debug metadata is under test.

## Dependencies
- Uses the normal Rust test environment unless compile flags or attributes narrow it.
- References `std` helpers such as `black_box`, panic, allocation, or formatting support depending on the file.
- Compiletest target/needs gates restrict execution to builders with the required architecture, ABI, features, or runtime support.
- Rustc codegen flags deliberately control optimization, debug info, target features, linker model, or codegen units.

## Integration points
- Integrated through Rust compiletest as a `tests/codegen-llvm` case: rustc emits LLVM IR and FileCheck consumes the `// CHECK` annotations.
- The file contains 13 FileCheck assertion line(s), making comments an executable part of the test contract.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.
- Unoptimized lowering expectations can be brittle because they observe rustc/LLVM before cleanup passes normalize IR.
- Debug metadata tests are brittle across DWARF/CodeView schema changes, LLVM metadata representation, and platform defaults.
- Target gates must stay aligned with ABI assumptions in the `CHECK` lines to avoid unrelated builder failures.

## Test/build signals
- Compiletest metadata: compile-flags: -Cdebuginfo=2 -Copt-level=0 -Zmir-enable-passes=+Inline; ignore-msvc; proc-macro: macro_def.rs.
- Representative FileCheck signals: `![[#var_dbg:]] = !DILocalVariable(name: "n",{{( arg: 1,)?}} scope: ![[#var_scope:]]`; `dbg_declare(ptr %n.dbg.spill{{[0-9]}}, ![[#var_dbg]], !DIExpression(), ![[#var_loc2:]])`; `dbg_declare(ptr %n.dbg.spill, ![[#var_dbg]], !DIExpression(), ![[#var_loc1:]])`; `![[#var_loc1]] = !DILocation`; `![[#var_inlinedAt1]] = !DILocation`.
- Source size: 52 line(s); report generated for work item `group_007209` using only the listed source file.
