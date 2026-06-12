# Research: sources/rust/tests/codegen-llvm/enum/enum-two-variants-match.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for enum layout/discriminant codegen, symbol visibility and linkage. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior. The file comments call out: This directly tests what we emit for these matches, rather than what happens after optimization, so it doesn't need to worry about extra flags on the instructions and is less susceptible to being broken on LLVM updates.

## Important APIs/data structures
- Compiletest directives: `compile-flags: -Copt-level=3 -C no-prepopulate-passes`, `only-64bit (because these discriminants are isize)`.
- Crate attributes: `crate_type = "lib"`.
- Use declarations and external crate links: `use std::cmp::Ordering::{self, *}`.
- Declared Rust items: function `option_match`, function `result_match`, function `option_bool_match`, function `option_ordering_match`, function `option_nonzero_match`.

## Control flow
- Exported/stable names anchor FileCheck labels to specific generated LLVM functions or globals.
- Pattern matching drives branch, switch, discriminant, or niche-layout paths in the emitted IR.
- `CHECK-LABEL` regions define the expected instruction sequence or metadata around individual functions.

## Dependencies
- Uses the normal Rust test environment unless compile flags or attributes narrow it.
- References `std` helpers such as `black_box`, panic, allocation, or formatting support depending on the file.
- Compiletest target/needs gates restrict execution to builders with the required architecture, ABI, features, or runtime support.
- Rustc codegen flags deliberately control optimization, debug info, target features, linker model, or codegen units.

## Integration points
- Integrated through Rust compiletest as a `tests/codegen-llvm` case: rustc emits LLVM IR and FileCheck consumes the `// CHECK` annotations.
- The file contains 62 FileCheck assertion line(s), making comments an executable part of the test contract.
- Explicit crate type selection affects linkage, visibility, metadata emission, or symbol export behavior.
- Stable symbol names connect Rust items to expected LLVM labels and declarations.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.
- Unoptimized lowering expectations can be brittle because they observe rustc/LLVM before cleanup passes normalize IR.
- Optimized IR expectations can shift when LLVM changes combining, attribute inference, or dead-code elimination.
- Target gates must stay aligned with ABI assumptions in the `CHECK` lines to avoid unrelated builder failures.

## Test/build signals
- Compiletest metadata: compile-flags: -Copt-level=3 -C no-prepopulate-passes; only-64bit (because these discriminants are isize).
- Representative FileCheck signals: `@option_match`; `br i1 %[[COND]], label %[[TRUE:[a-z0-9]+]], label %[[FALSE:[a-z0-9]+]]`; `store i16 13, ptr %[[OUT]]`; `store i16 42, ptr %[[OUT]]`; `%[[RET:.+]] = load i16, ptr %[[OUT]]`.
- Source size: 130 line(s); report generated for work item `group_007209` using only the listed source file.
