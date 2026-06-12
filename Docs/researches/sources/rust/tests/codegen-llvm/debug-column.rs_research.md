# Research: sources/rust/tests/codegen-llvm/debug-column.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for FFI attributes and ABI lowering, debug information emission. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior. The file comments call out: Verify that debuginfo column numbers are 1-based byte offsets. Column numbers are 1-based. Regression test for #65437.

## Important APIs/data structures
- Compiletest directives: `ignore-msvc`, `compile-flags: -C debuginfo=2`.
- Declared Rust items: function `main`, function `giraffe`, function `turtle`.
- Foreign ABI declarations: extern "C" `giraffe`, extern "C" `turtle`.

## Control flow
- A `main` function forces construction or use of the values whose IR/debug metadata is under test.
- ABI-facing declarations or definitions exercise rustc lowering across foreign or explicit calling conventions.
- Unsafe code is used where the test needs raw pointers, FFI, variadics, assembly, or intrinsic-level behavior.

## Dependencies
- Uses the normal Rust test environment unless compile flags or attributes narrow it.
- Compiletest target/needs gates restrict execution to builders with the required architecture, ABI, features, or runtime support.
- Rustc codegen flags deliberately control optimization, debug info, target features, linker model, or codegen units.

## Integration points
- Integrated through Rust compiletest as a `tests/codegen-llvm` case: rustc emits LLVM IR and FileCheck consumes the `// CHECK` annotations.
- The file contains 4 FileCheck assertion line(s), making comments an executable part of the test contract.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.
- Debug metadata tests are brittle across DWARF/CodeView schema changes, LLVM metadata representation, and platform defaults.
- Target gates must stay aligned with ABI assumptions in the `CHECK` lines to avoid unrelated builder failures.
- Unsafe and FFI constructs intentionally rely on exact ABI and validity assumptions.

## Test/build signals
- Compiletest metadata: ignore-msvc; compile-flags: -C debuginfo=2.
- Representative FileCheck signals: `call void @giraffe(){{( #[0-9]+)?}}, !dbg [[A:!.*]]`; `call void @turtle(){{( #[0-9]+)?}}, !dbg [[B:!.*]]`; `[[A]] = !DILocation(line: 11, column: 9,`; `[[B]] = !DILocation(line: 15, column: 10,`.
- Source size: 25 line(s); report generated for work item `group_007209` using only the listed source file.
