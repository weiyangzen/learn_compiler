# Research: sources/rust/tests/codegen-llvm/coroutine-debug.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for debug information emission, coroutine/generator lowering. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior. The file comments call out: Verify debuginfo for coroutines: - Each variant points to the file and line of its yield point - The discriminants are marked artificial - Other fields are not marked artificial FIXME: No way to reliably check the filename.

## Important APIs/data structures
- Compiletest directives: `compile-flags: -C debuginfo=2`, `edition: 2018`, `ignore-msvc`.
- Crate attributes: `feature(coroutines, coroutine_trait)`.
- Use declarations and external crate links: `use std::ops::Coroutine`.
- Declared Rust items: function `coroutine_test`, function `main`.

## Control flow
- A `main` function forces construction or use of the values whose IR/debug metadata is under test.

## Dependencies
- Uses the normal Rust test environment unless compile flags or attributes narrow it.
- References `std` helpers such as `black_box`, panic, allocation, or formatting support depending on the file.
- Compiletest target/needs gates restrict execution to builders with the required architecture, ABI, features, or runtime support.
- Rustc codegen flags deliberately control optimization, debug info, target features, linker model, or codegen units.

## Integration points
- Integrated through Rust compiletest as a `tests/codegen-llvm` case: rustc emits LLVM IR and FileCheck consumes the `// CHECK` annotations.
- The file contains 36 FileCheck assertion line(s), making comments an executable part of the test contract.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.
- Debug metadata tests are brittle across DWARF/CodeView schema changes, LLVM metadata representation, and platform defaults.
- Target gates must stay aligned with ABI assumptions in the `CHECK` lines to avoid unrelated builder failures.

## Test/build signals
- Compiletest metadata: compile-flags: -C debuginfo=2; edition: 2018; ignore-msvc.
- Representative FileCheck signals: `[[GEN_FN:!.*]] = !DINamespace(name: "coroutine_test"`; `[[GEN:!.*]] = !DICompositeType(tag: DW_TAG_structure_type, name: "{coroutine_env#0}", scope: [[GEN_FN]]`; `[[VARIANT:!.*]] = !DICompositeType(tag: DW_TAG_variant_part, scope: [[GEN]],`; `{{!.*}} = !DIDerivedType(tag: DW_TAG_member, name: "0", scope: [[VARIANT]],`; `{{!.*}} = !DICompositeType(tag: DW_TAG_structure_type, name: "Unresumed", scope: [[GEN]],`.
- Source size: 64 line(s); report generated for work item `group_007209` using only the listed source file.
