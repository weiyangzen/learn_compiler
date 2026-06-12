# Research: sources/rust/tests/codegen-llvm/frame-pointer-cli-control.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for frame pointer codegen policy, symbol visibility and linkage. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior. The file comments call out: The frame pointer register (x29) must always address a valid frame record. Some functions — force-on-SAME: {{.*}}"frame-pointer"="all" aarch64-apple-SAME: {{.*}}"frame-pointer"="non-leaf" aarch64-apple-on-SAME: {{.*}}"frame-pointer"="all" yes, we are testing this doesn't do anything: aarch64-apple-off-SAME: {{.*}}"frame-pointer...

## Important APIs/data structures
- Compiletest directives: `add-minicore`, `compile-flags: --crate-type=rlib -Copt-level=0`, `revisions: force-on aarch64-apple aarch64-apple-on aarch64-apple-off`, `[force-on] compile-flags: -Cforce-frame-pointers=on`, `[aarch64-apple] needs-llvm-components: aarch64`, `[aarch64-apple] compile-flags: --target=aarch64-apple-darwin`, `[aarch64-apple-on] needs-llvm-components: aarch64`, `[aarch64-apple-on] compile-flags: --target=aarch64-apple-darwin -Cforce-frame-pointers=on``, plus 2 more directive(s).
- Crate attributes: `feature(no_core, lang_items)`, `no_core`.
- Use declarations and external crate links: `extern crate minicore`.
- Declared Rust items: function `peach`.

## Control flow
- Exported/stable names anchor FileCheck labels to specific generated LLVM functions or globals.

## Dependencies
- Uses the normal Rust test environment unless compile flags or attributes narrow it.
- Compiletest target/needs gates restrict execution to builders with the required architecture, ABI, features, or runtime support.
- Rustc codegen flags deliberately control optimization, debug info, target features, linker model, or codegen units.

## Integration points
- Integrated through Rust compiletest as a `tests/codegen-llvm` case: rustc emits LLVM IR and FileCheck consumes the `// CHECK` annotations.
- The file contains 3 FileCheck assertion line(s), making comments an executable part of the test contract.
- Stable symbol names connect Rust items to expected LLVM labels and declarations.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.
- Unoptimized lowering expectations can be brittle because they observe rustc/LLVM before cleanup passes normalize IR.
- Target gates must stay aligned with ABI assumptions in the `CHECK` lines to avoid unrelated builder failures.

## Test/build signals
- Compiletest metadata: add-minicore; compile-flags: --crate-type=rlib -Copt-level=0; revisions: force-on aarch64-apple aarch64-apple-on aarch64-apple-off; [force-on] compile-flags: -Cforce-frame-pointers=on; [aarch64-apple] needs-llvm-components: aarch64; [aarch64-apple] compile-flags: --target=aarch64-apple-darwin; [aarch64-apple-on] needs-llvm-components: aarch64; plus 3 more.
- Representative FileCheck signals: `attributes [[PEACH_ATTRS]] = {`.
- Source size: 61 line(s); report generated for work item `group_007209` using only the listed source file.
