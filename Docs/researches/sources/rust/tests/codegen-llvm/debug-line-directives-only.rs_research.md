# Research: sources/rust/tests/codegen-llvm/debug-line-directives-only.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for FFI attributes and ABI lowering, debug information emission, constant emission and optimization. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior. The file comments call out: Verify that the only debuginfo generated are the line directives.

## Important APIs/data structures
- Compiletest directives: `compile-flags: -C debuginfo=line-directives-only`.
- Declared Rust items: function `creator`, function `save`, function `main`, struct `StructType`.
- Foreign ABI declarations: extern "C" `creator`, extern "C" `save`.

## Control flow
- A `main` function forces construction or use of the values whose IR/debug metadata is under test.
- ABI-facing declarations or definitions exercise rustc lowering across foreign or explicit calling conventions.
- Unsafe code is used where the test needs raw pointers, FFI, variadics, assembly, or intrinsic-level behavior.

## Dependencies
- Uses the normal Rust test environment unless compile flags or attributes narrow it.
- Rustc codegen flags deliberately control optimization, debug info, target features, linker model, or codegen units.

## Integration points
- Integrated through Rust compiletest as a `tests/codegen-llvm` case: rustc emits LLVM IR and FileCheck consumes the `// CHECK` annotations.
- The file contains 4 FileCheck assertion line(s), making comments an executable part of the test contract.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.
- Debug metadata tests are brittle across DWARF/CodeView schema changes, LLVM metadata representation, and platform defaults.
- Unsafe and FFI constructs intentionally rely on exact ABI and validity assumptions.

## Test/build signals
- Compiletest metadata: compile-flags: -C debuginfo=line-directives-only.
- Representative FileCheck signals: `!DICompileUnit`; `!DILocation`; `!DIBasicType`.
- Source size: 27 line(s); report generated for work item `group_007209` using only the listed source file.
