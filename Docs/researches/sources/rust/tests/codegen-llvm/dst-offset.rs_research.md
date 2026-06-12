# Research: sources/rust/tests/codegen-llvm/dst-offset.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for FFI attributes and ABI lowering, DST/fat pointer metadata, symbol visibility and linkage. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior. The file comments call out: ! This file tests that we correctly generate GEP instructions for DST ! field offsets. Hack to get the correct type for usize

## Important APIs/data structures
- Compiletest directives: `compile-flags: -C no-prepopulate-passes -Copt-level=0`.
- Crate attributes: `crate_type = "lib"`, `feature(extern_types, sized_hierarchy)`.
- Use declarations and external crate links: `use std::marker::PointeeSized`, `use std::ptr::addr_of`.
- Declared Rust items: function `helper`, function `dst_dyn_trait_offset`, function `dst_slice_offset`, function `packed_dst_slice_offset`, function `dst_extern`, struct `Dst`, struct `PackedDstSlice`.
- Notable operations exercised: `addr_of`.

## Control flow
- Exported/stable names anchor FileCheck labels to specific generated LLVM functions or globals.
- ABI-facing declarations or definitions exercise rustc lowering across foreign or explicit calling conventions.
- `CHECK-LABEL` regions define the expected instruction sequence or metadata around individual functions.

## Dependencies
- Uses the normal Rust test environment unless compile flags or attributes narrow it.
- References `std` helpers such as `black_box`, panic, allocation, or formatting support depending on the file.
- Rustc codegen flags deliberately control optimization, debug info, target features, linker model, or codegen units.

## Integration points
- Integrated through Rust compiletest as a `tests/codegen-llvm` case: rustc emits LLVM IR and FileCheck consumes the `// CHECK` annotations.
- The file contains 24 FileCheck assertion line(s), making comments an executable part of the test contract.
- Explicit crate type selection affects linkage, visibility, metadata emission, or symbol export behavior.
- Stable symbol names connect Rust items to expected LLVM labels and declarations.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.
- Unoptimized lowering expectations can be brittle because they observe rustc/LLVM before cleanup passes normalize IR.
- Unsafe and FFI constructs intentionally rely on exact ABI and validity assumptions.

## Test/build signals
- Compiletest metadata: compile-flags: -C no-prepopulate-passes -Copt-level=0.
- Representative FileCheck signals: `@helper([[USIZE:i[0-9]+]] %_1)`; `@dst_dyn_trait_offset(ptr align {{[0-9]+}} [[DATA_PTR:%.+]], ptr align {{[0-9]+}} [[VTABLE_PTR:%.+]])`; `load [[USIZE]], ptr [[SIZE_PTR]]`; `load [[USIZE]], ptr [[ALIGN_PTR]]`; `@dst_slice_offset`.
- Source size: 84 line(s); report generated for work item `group_007209` using only the listed source file.
