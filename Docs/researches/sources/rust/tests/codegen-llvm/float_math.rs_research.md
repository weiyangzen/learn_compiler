# Research: sources/rust/tests/codegen-llvm/float_math.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for floating-point codegen, symbol visibility and linkage. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior.

## Important APIs/data structures
- Compiletest directives: `compile-flags: -C no-prepopulate-passes`.
- Crate attributes: `crate_type = "lib"`, `feature(core_intrinsics)`.
- Use declarations and external crate links: `use std::intrinsics::{`.
- Declared Rust items: function `add`, function `test_fadd_algebraic`, function `test_fsub_algebraic`, function `test_fmul_algebraic`, function `test_fdiv_algebraic`, function `test_frem_algebraic`, function `test_fadd_fast`, function `test_fsub_fast`, function `test_fmul_fast`, function `test_fdiv_fast`, function `test_frem_fast`.

## Control flow
- Exported/stable names anchor FileCheck labels to specific generated LLVM functions or globals.
- Unsafe code is used where the test needs raw pointers, FFI, variadics, assembly, or intrinsic-level behavior.
- `CHECK-LABEL` regions define the expected instruction sequence or metadata around individual functions.

## Dependencies
- Uses the normal Rust test environment unless compile flags or attributes narrow it.
- References `std` helpers such as `black_box`, panic, allocation, or formatting support depending on the file.
- Rustc codegen flags deliberately control optimization, debug info, target features, linker model, or codegen units.

## Integration points
- Integrated through Rust compiletest as a `tests/codegen-llvm` case: rustc emits LLVM IR and FileCheck consumes the `// CHECK` annotations.
- The file contains 23 FileCheck assertion line(s), making comments an executable part of the test contract.
- Explicit crate type selection affects linkage, visibility, metadata emission, or symbol export behavior.
- Stable symbol names connect Rust items to expected LLVM labels and declarations.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.
- Unoptimized lowering expectations can be brittle because they observe rustc/LLVM before cleanup passes normalize IR.
- Unsafe and FFI constructs intentionally rely on exact ABI and validity assumptions.

## Test/build signals
- Compiletest metadata: compile-flags: -C no-prepopulate-passes.
- Representative FileCheck signals: `@add`; `@test_fadd_algebraic`; `@test_fsub_algebraic`; `@test_fmul_algebraic`; `@test_fdiv_algebraic`.
- Source size: 87 line(s); report generated for work item `group_007209` using only the listed source file.
