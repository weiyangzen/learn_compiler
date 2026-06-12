# Research: sources/rust/tests/codegen-llvm/function-arguments-noopt.rs

## Purpose

`sources/rust/tests/codegen-llvm/function-arguments-noopt.rs` is a Rust `codegen-llvm` test for function argument ABI attributes, scalar validity ranges, pointer aliasing, and aggregate passing. Local comments add context: This test checks that arguments/returns in opt-level=0 builds, while lacking attributes used for optimization, still have ABI-affecting attributes. It is driven by compile flags `-C opt-level=0 -C no-prepopulate-passes`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`, `feature(rustc_attrs)`. Declared items: `struct S`, `fn boolean`, `fn boolean_call`, `fn borrow`, `fn borrow_mut`, `fn borrow_call`, `fn struct_`, `fn struct_call`, `fn enum_`, `fn enum_call`. Checked LLVM symbols include `boolean`, `boolean_call`, `borrow`, `borrow_mut`, `borrow_call`, `struct_`, `struct_call`, `enum_`, `enum_call`. The test contains 13 FileCheck directives (CHECK: 9, CHECK-LABEL: 4).

## Control Flow

The harness compiles exported or internal functions such as `boolean`, `boolean_call`, `borrow`, `borrow_mut`, `borrow_call`, `struct_`, `struct_call`, `enum_`, `enum_call`. Notable control-flow constructs or call sites include `for`, `while`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -C opt-level=0 -C no-prepopulate-passes unstable feature gates: rustc_attrs

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. The test depends on a specific optimization-pass shape, so unrelated pass-manager changes can alter the expected IR.

## Test and Build Signals

Harness directives: `compile-flags: -C opt-level=0 -C no-prepopulate-passes`. FileCheck validates 13 expected IR patterns; representative prefixes are `CHECK`, `CHECK-LABEL`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
