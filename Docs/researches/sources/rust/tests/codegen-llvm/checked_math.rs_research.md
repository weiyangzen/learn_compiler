# Research: sources/rust/tests/codegen-llvm/checked_math.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for checked arithmetic intrinsic lowering, symbol visibility and linkage. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior. The file comments call out: Because the result of something like `u32::checked_sub` can only be used if it didn't overflow, make sure that LLVM actually knows that in optimized builds. Thanks to poison semantics, this doesn't even need branches. Note that `shl` and `shr` in LLVM are already unchecked. So rather than looking for no-wrap flags, we just need there to not be any masking.

## Important APIs/data structures
- Compiletest directives: `compile-flags: -Copt-level=3 -Z merge-functions=disabled`.
- Crate attributes: `crate_type = "lib"`.
- Declared Rust items: function `checked_sub_unsigned`, function `checked_shl_unsigned`, function `checked_shr_unsigned`, function `checked_shl_signed`, function `checked_shr_signed`, function `checked_add_one_unwrap_unsigned`.
- Notable operations exercised: `checked_`.

## Control flow
- Exported/stable names anchor FileCheck labels to specific generated LLVM functions or globals.
- `CHECK-LABEL` regions define the expected instruction sequence or metadata around individual functions.

## Dependencies
- Uses the normal Rust test environment unless compile flags or attributes narrow it.
- Rustc codegen flags deliberately control optimization, debug info, target features, linker model, or codegen units.

## Integration points
- Integrated through Rust compiletest as a `tests/codegen-llvm` case: rustc emits LLVM IR and FileCheck consumes the `// CHECK` annotations.
- The file contains 54 FileCheck assertion line(s), making comments an executable part of the test contract.
- Explicit crate type selection affects linkage, visibility, metadata emission, or symbol export behavior.
- Stable symbol names connect Rust items to expected LLVM labels and declarations.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.
- Optimized IR expectations can shift when LLVM changes combining, attribute inference, or dead-code elimination.

## Test/build signals
- Compiletest metadata: compile-flags: -Copt-level=3 -Z merge-functions=disabled.
- Representative FileCheck signals: `@checked_sub_unsigned`; `%[[IS_SOME:.+]] = icmp uge i16 %a, %b`; `%[[DIFF_U:.+]] = select i1 %[[IS_SOME]], i16 %[[DIFF_P]], i16 undef`; `ret { i16, i16 } %[[R1]]`; `@checked_shl_unsigned`.
- Source size: 99 line(s); report generated for work item `group_007209` using only the listed source file.
