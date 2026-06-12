# Research: sources/rust/tests/codegen-llvm/enum/enum-aggregate.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for enum layout/discriminant codegen, inlining/linkage behavior, symbol visibility and linkage. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior. The file comments call out: Actually reaching this would be UB, so we don't actually build a result.

## Important APIs/data structures
- Compiletest directives: `compile-flags: -Copt-level=0 -Cno-prepopulate-passes`, `only-64bit`.
- Crate attributes: `crate_type = "lib"`, `feature(pattern_types, pattern_type_macro)`.
- Use declarations and external crate links: `use std::cmp::Ordering`, `use std::num::NonZero`, `use std::ptr::NonNull`.
- Declared Rust items: function `make_some_bool`, function `make_none_bool`, function `make_some_ordering`, function `make_some_u16`, function `make_none_u16`, function `make_some_nzu32`, function `make_ok_ptr`, function `make_ok_int`, function `make_some_ref`, function `make_none_ref`, function `make_err_generic`, function `make_uninhabited_err_indirectly`, function `make_fully_uninhabited_result`, function `make_none_newtype_index`, struct `NewtypeIndex`, enum `Never`.
- Notable operations exercised: `llvm.`.

## Control flow
- Exported/stable names anchor FileCheck labels to specific generated LLVM functions or globals.
- `CHECK-LABEL` regions define the expected instruction sequence or metadata around individual functions.

## Dependencies
- Uses the normal Rust test environment unless compile flags or attributes narrow it.
- References `std` helpers such as `black_box`, panic, allocation, or formatting support depending on the file.
- Compiletest target/needs gates restrict execution to builders with the required architecture, ABI, features, or runtime support.
- Rustc codegen flags deliberately control optimization, debug info, target features, linker model, or codegen units.

## Integration points
- Integrated through Rust compiletest as a `tests/codegen-llvm` case: rustc emits LLVM IR and FileCheck consumes the `// CHECK` annotations.
- The file contains 51 FileCheck assertion line(s), making comments an executable part of the test contract.
- Explicit crate type selection affects linkage, visibility, metadata emission, or symbol export behavior.
- Stable symbol names connect Rust items to expected LLVM labels and declarations.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.
- Unoptimized lowering expectations can be brittle because they observe rustc/LLVM before cleanup passes normalize IR.
- Target gates must stay aligned with ABI assumptions in the `CHECK` lines to avoid unrelated builder failures.

## Test/build signals
- Compiletest metadata: compile-flags: -Copt-level=0 -Cno-prepopulate-passes; only-64bit.
- Representative FileCheck signals: `ret i8 %[[WIDER]]`; `ret i8 2`; `ret i8 %x`; `ret { i16, i16 } %0`; `ret { i16, i16 } { i16 0, i16 undef }`.
- Source size: 137 line(s); report generated for work item `group_007209` using only the listed source file.
