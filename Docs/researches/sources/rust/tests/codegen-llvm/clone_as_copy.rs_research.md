# Research: sources/rust/tests/codegen-llvm/clone_as_copy.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for debug information emission, Clone/Copy codegen, symbol visibility and linkage. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior. The file comments call out: From https://github.com/rust-lang/rust/issues/128081. Ensure that we only generate a memcpy instruction.

## Important APIs/data structures
- Compiletest directives: `revisions: DEBUGINFO NODEBUGINFO`, `compile-flags: -Copt-level=3 -Cno-prepopulate-passes`, `[DEBUGINFO] compile-flags: -Cdebuginfo=full`.
- Crate attributes: `crate_type = "lib"`.
- Declared Rust items: function `clone_only`, struct `SubCloneAndCopy`, struct `CloneOnly`.
- Notable operations exercised: `llvm.`.

## Control flow
- Exported/stable names anchor FileCheck labels to specific generated LLVM functions or globals.
- `CHECK-LABEL` regions define the expected instruction sequence or metadata around individual functions.

## Dependencies
- Uses the normal Rust test environment unless compile flags or attributes narrow it.
- Rustc codegen flags deliberately control optimization, debug info, target features, linker model, or codegen units.

## Integration points
- Integrated through Rust compiletest as a `tests/codegen-llvm` case: rustc emits LLVM IR and FileCheck consumes the `// CHECK` annotations.
- The file contains 6 FileCheck assertion line(s), making comments an executable part of the test contract.
- Explicit crate type selection affects linkage, visibility, metadata emission, or symbol export behavior.
- Stable symbol names connect Rust items to expected LLVM labels and declarations.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.
- Unoptimized lowering expectations can be brittle because they observe rustc/LLVM before cleanup passes normalize IR.
- Optimized IR expectations can shift when LLVM changes combining, attribute inference, or dead-code elimination.
- Debug metadata tests are brittle across DWARF/CodeView schema changes, LLVM metadata representation, and platform defaults.

## Test/build signals
- Compiletest metadata: revisions: DEBUGINFO NODEBUGINFO; compile-flags: -Copt-level=3 -Cno-prepopulate-passes; [DEBUGINFO] compile-flags: -Cdebuginfo=full.
- Representative FileCheck signals: `define {{.*}}@clone_only(`; `call {{.*}}clone`; `store i8`; `store i32`; `call void @llvm.memcpy`.
- Source size: 40 line(s); report generated for work item `group_007209` using only the listed source file.
