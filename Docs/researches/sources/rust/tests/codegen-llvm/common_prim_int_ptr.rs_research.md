# Research: sources/rust/tests/codegen-llvm/common_prim_int_ptr.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for symbol visibility and linkage. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior. The file comments call out: Tests that codegen works properly when enums like `Result<usize, Box<()>>` are represented as `{ u64, ptr }`, i.e., for `Ok(123)`, `123` is stored as a pointer.

## Important APIs/data structures
- Compiletest directives: `compile-flags: -Copt-level=3`.
- Crate attributes: `crate_type = "lib"`, `feature(core_intrinsics)`.
- Declared Rust items: function `insert_int`, function `insert_box`, function `extract_int`, function `extract_box`.

## Control flow
- Exported/stable names anchor FileCheck labels to specific generated LLVM functions or globals.
- Pattern matching drives branch, switch, discriminant, or niche-layout paths in the emitted IR.
- Unsafe code is used where the test needs raw pointers, FFI, variadics, assembly, or intrinsic-level behavior.
- `CHECK-LABEL` regions define the expected instruction sequence or metadata around individual functions.

## Dependencies
- Uses the normal Rust test environment unless compile flags or attributes narrow it.
- References `std` helpers such as `black_box`, panic, allocation, or formatting support depending on the file.
- Rustc codegen flags deliberately control optimization, debug info, target features, linker model, or codegen units.

## Integration points
- Integrated through Rust compiletest as a `tests/codegen-llvm` case: rustc emits LLVM IR and FileCheck consumes the `// CHECK` annotations.
- The file contains 17 FileCheck assertion line(s), making comments an executable part of the test contract.
- Explicit crate type selection affects linkage, visibility, metadata emission, or symbol export behavior.
- Stable symbol names connect Rust items to expected LLVM labels and declarations.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.
- Optimized IR expectations can shift when LLVM changes combining, attribute inference, or dead-code elimination.
- Unsafe and FFI constructs intentionally rely on exact ABI and validity assumptions.

## Test/build signals
- Compiletest metadata: compile-flags: -Copt-level=3.
- Representative FileCheck signals: `@insert_int`; `ret { [[USIZE]], ptr } %[[R]]`; `@insert_box`; `@extract_int`; `ret [[USIZE]] [[TEMP]]`.
- Source size: 51 line(s); report generated for work item `group_007209` using only the listed source file.
