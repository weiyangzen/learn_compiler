# Research: sources/rust/tests/codegen-llvm/fixed-x18.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for symbol visibility and linkage. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior. The file comments call out: Test that the `reserve-x18` target feature is (not) emitted when the `-Zfixed-x18` flag is (not) set. unset-NOT: attributes #0 = { {{.*}}"target-features"="{{[^"]*}}+reserve-x18{{.*}} } set: attributes #0 = { {{.*}}"target-features"="{{[^"]*}}+reserve-x18{{.*}} }

## Important APIs/data structures
- Compiletest directives: `add-minicore`, `revisions: unset set`, `needs-llvm-components: aarch64`, `compile-flags: --target aarch64-unknown-none`, `[set] compile-flags: -Zfixed-x18`.
- Crate attributes: `crate_type = "lib"`, `feature(no_core, lang_items)`, `no_core`.
- Use declarations and external crate links: `extern crate minicore`, `use minicore::*`.
- Declared Rust items: function `foo`.

## Control flow
- Exported/stable names anchor FileCheck labels to specific generated LLVM functions or globals.

## Dependencies
- Uses the normal Rust test environment unless compile flags or attributes narrow it.
- References `core` APIs directly.
- Compiletest target/needs gates restrict execution to builders with the required architecture, ABI, features, or runtime support.
- Rustc codegen flags deliberately control optimization, debug info, target features, linker model, or codegen units.

## Integration points
- Integrated through Rust compiletest as a `tests/codegen-llvm` case: rustc emits LLVM IR and FileCheck consumes the `// CHECK` annotations.
- The file contains 1 FileCheck assertion line(s), making comments an executable part of the test contract.
- Explicit crate type selection affects linkage, visibility, metadata emission, or symbol export behavior.
- Stable symbol names connect Rust items to expected LLVM labels and declarations.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.
- Target gates must stay aligned with ABI assumptions in the `CHECK` lines to avoid unrelated builder failures.

## Test/build signals
- Compiletest metadata: add-minicore; revisions: unset set; needs-llvm-components: aarch64; compile-flags: --target aarch64-unknown-none; [set] compile-flags: -Zfixed-x18.
- Representative FileCheck signals: `@foo() unnamed_addr #0`.
- Source size: 23 line(s); report generated for work item `group_007209` using only the listed source file.
