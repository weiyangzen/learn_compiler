# Research: sources/rust/tests/codegen-llvm/enum/enum-discriminant-eq.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for enum layout/discriminant codegen, symbol visibility and linkage. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior. The file comments call out: The `derive(PartialEq)` on enums with field-less variants compares discriminants, so make sure we emit that in some reasonable way. A type that's bigger than `isize`, unlike the usual cases that have small tags.

## Important APIs/data structures
- Compiletest directives: `compile-flags: -Copt-level=3 -Zmerge-functions=disabled`, `only-64bit`.
- Crate attributes: `crate_type = "lib"`, `feature(ascii_char)`, `feature(core_intrinsics)`, `feature(repr128)`.
- Use declarations and external crate links: `use std::ascii::Char as AC`, `use std::cmp::Ordering`, `use std::intrinsics::discriminant_value`, `use std::num::NonZero`.
- Declared Rust items: function `opt_bool_eq_discr`, function `opt_ord_eq_discr`, function `opt_nz32_eq_discr`, function `opt_ac_eq_discr`, function `opt_giant_eq_discr`, function `mid_bool_eq_discr`, function `mid_ord_eq_discr`, function `mid_nz32_eq_discr`, function `mid_ac_eq_discr`, function `mid_giant_eq_discr`, function `mid_bool_is_thing`, function `mid_ord_is_thing`, function `mid_nz32_is_thing`, function `mid_ac_is_thing`, function `mid_giant_is_thing`, enum `Giant`, enum `Mid`.
- Notable operations exercised: `discriminant_value`, `llvm.`.

## Control flow
- Unsafe code is used where the test needs raw pointers, FFI, variadics, assembly, or intrinsic-level behavior.
- `CHECK-LABEL` regions define the expected instruction sequence or metadata around individual functions.

## Dependencies
- Uses the normal Rust test environment unless compile flags or attributes narrow it.
- References `std` helpers such as `black_box`, panic, allocation, or formatting support depending on the file.
- Compiletest target/needs gates restrict execution to builders with the required architecture, ABI, features, or runtime support.
- Rustc codegen flags deliberately control optimization, debug info, target features, linker model, or codegen units.

## Integration points
- Integrated through Rust compiletest as a `tests/codegen-llvm` case: rustc emits LLVM IR and FileCheck consumes the `// CHECK` annotations.
- The file contains 89 FileCheck assertion line(s), making comments an executable part of the test contract.
- Explicit crate type selection affects linkage, visibility, metadata emission, or symbol export behavior.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.
- Optimized IR expectations can shift when LLVM changes combining, attribute inference, or dead-code elimination.
- Target gates must stay aligned with ABI assumptions in the `CHECK` lines to avoid unrelated builder failures.
- Unsafe and FFI constructs intentionally rely on exact ABI and validity assumptions.

## Test/build signals
- Compiletest metadata: compile-flags: -Copt-level=3 -Zmerge-functions=disabled; only-64bit.
- Representative FileCheck signals: `@opt_bool_eq_discr(`; `%[[A:.+]] = icmp ne i8 %a, 2`; `%[[B:.+]] = icmp eq i8 %b, 2`; `ret i1 %[[R]]`; `@opt_ord_eq_discr(`.
- Source size: 219 line(s); report generated for work item `group_007209` using only the listed source file.
