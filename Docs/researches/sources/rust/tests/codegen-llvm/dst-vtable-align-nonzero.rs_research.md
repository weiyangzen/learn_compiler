# Research: sources/rust/tests/codegen-llvm/dst-vtable-align-nonzero.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for DST/fat pointer metadata, symbol visibility and linkage. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior. The file comments call out: This test checks that we annotate alignment loads from vtables with nonzero range metadata, and that this allows LLVM to eliminate redundant `align >= 1` checks.

## Important APIs/data structures
- Compiletest directives: `compile-flags: -Copt-level=3 -Z merge-functions=disabled`.
- Crate attributes: `crate_type = "lib"`, `feature(core_intrinsics)`.
- Declared Rust items: function `f`, function `eliminates_runtime_check_when_align_1`, function `does_not_eliminate_runtime_check_when_align_2`, function `align_load_from_align_of_val`, function `align_load_from_vtable_align_intrinsic`, struct `WrapperWithAlign1`, struct `WrapperWithAlign2`, struct `Struct`, trait `Trait`.
- Notable operations exercised: `transmute`, `llvm.`.

## Control flow
- Exported/stable names anchor FileCheck labels to specific generated LLVM functions or globals.
- Unsafe code is used where the test needs raw pointers, FFI, variadics, assembly, or intrinsic-level behavior.
- `CHECK-LABEL` regions define the expected instruction sequence or metadata around individual functions.

## Dependencies
- Uses the normal Rust test environment unless compile flags or attributes narrow it.
- References `core` APIs directly.
- Rustc codegen flags deliberately control optimization, debug info, target features, linker model, or codegen units.

## Integration points
- Integrated through Rust compiletest as a `tests/codegen-llvm` case: rustc emits LLVM IR and FileCheck consumes the `// CHECK` annotations.
- The file contains 15 FileCheck assertion line(s), making comments an executable part of the test contract.
- Explicit crate type selection affects linkage, visibility, metadata emission, or symbol export behavior.
- Stable symbol names connect Rust items to expected LLVM labels and declarations.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.
- Optimized IR expectations can shift when LLVM changes combining, attribute inference, or dead-code elimination.
- Unsafe and FFI constructs intentionally rely on exact ABI and validity assumptions.

## Test/build signals
- Compiletest metadata: compile-flags: -Copt-level=3 -Z merge-functions=disabled.
- Representative FileCheck signals: `@eliminates_runtime_check_when_align_1`; `load [[USIZE:i[0-9]+]], {{.+}} !range [[RANGE_META:![0-9]+]]`; `llvm.umax`; `icmp`; `select`.
- Source size: 67 line(s); report generated for work item `group_007209` using only the listed source file.
