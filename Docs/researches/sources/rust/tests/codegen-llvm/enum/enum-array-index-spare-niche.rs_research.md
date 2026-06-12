# Research: sources/rust/tests/codegen-llvm/enum/enum-array-index-spare-niche.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for enum layout/discriminant codegen, Clone/Copy codegen, symbol visibility and linkage. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior. The file comments call out: ! Regression test for https://github.com/rust-lang/rust/issues/113899. ! When indexing into an array of an enum type with spare niches, the compiler ! used to emit a superfluous branch checking whether the loaded value was ! a niche valu... There should be exactly one comparison: the bounds check on `x`. There must be no second comparison checking the discriminant against the niche value used by `Option<Outer>` (from `get()`).

## Important APIs/data structures
- Compiletest directives: `compile-flags: -Copt-level=3`.
- Crate attributes: `crate_type = "lib"`.
- Declared Rust items: function `test`, struct `Error`, enum `Outer`.

## Control flow
- Exported/stable names anchor FileCheck labels to specific generated LLVM functions or globals.
- `CHECK-LABEL` regions define the expected instruction sequence or metadata around individual functions.

## Dependencies
- Uses the normal Rust test environment unless compile flags or attributes narrow it.
- Rustc codegen flags deliberately control optimization, debug info, target features, linker model, or codegen units.

## Integration points
- Integrated through Rust compiletest as a `tests/codegen-llvm` case: rustc emits LLVM IR and FileCheck consumes the `// CHECK` annotations.
- The file contains 4 FileCheck assertion line(s), making comments an executable part of the test contract.
- Explicit crate type selection affects linkage, visibility, metadata emission, or symbol export behavior.
- Stable symbol names connect Rust items to expected LLVM labels and declarations.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.
- Optimized IR expectations can shift when LLVM changes combining, attribute inference, or dead-code elimination.

## Test/build signals
- Compiletest metadata: compile-flags: -Copt-level=3.
- Representative FileCheck signals: `@test`; `icmp ult`; `icmp`; `ret void`.
- Source size: 28 line(s); report generated for work item `group_007209` using only the listed source file.
