# Research: sources/rust/tests/codegen-llvm/dead_on_return.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for symbol visibility and linkage. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior. The file comments call out: Check that the old string is deallocated, but a new one is not initialized.

## Important APIs/data structures
- Compiletest directives: `compile-flags: -C opt-level=3`.
- Crate attributes: `crate_type = "lib"`, `allow(unused_assignments, unused_variables)`.
- Declared Rust items: function `test_str_new`, function `test_str_take`, function `test_array_store`.
- Notable operations exercised: `llvm.`.

## Control flow
- Unsafe code is used where the test needs raw pointers, FFI, variadics, assembly, or intrinsic-level behavior.
- `CHECK-LABEL` regions define the expected instruction sequence or metadata around individual functions.

## Dependencies
- Uses the normal Rust test environment unless compile flags or attributes narrow it.
- References `core` APIs directly.
- Rustc codegen flags deliberately control optimization, debug info, target features, linker model, or codegen units.

## Integration points
- Integrated through Rust compiletest as a `tests/codegen-llvm` case: rustc emits LLVM IR and FileCheck consumes the `// CHECK` annotations.
- The file contains 10 FileCheck assertion line(s), making comments an executable part of the test contract.
- Explicit crate type selection affects linkage, visibility, metadata emission, or symbol export behavior.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.
- Optimized IR expectations can shift when LLVM changes combining, attribute inference, or dead-code elimination.
- Unsafe and FFI constructs intentionally rely on exact ABI and validity assumptions.

## Test/build signals
- Compiletest metadata: compile-flags: -C opt-level=3.
- Representative FileCheck signals: `@test_str_new`; `store`; `@test_str_take`; `call void @llvm.memcpy`; `@test_array_store`.
- Source size: 30 line(s); report generated for work item `group_007209` using only the listed source file.
