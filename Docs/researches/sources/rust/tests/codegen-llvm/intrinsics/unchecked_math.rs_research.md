# Research: sources/rust/tests/codegen-llvm/intrinsics/unchecked_math.rs

## Purpose

`sources/rust/tests/codegen-llvm/intrinsics/unchecked_math.rs` is a Rust `codegen-llvm` test for lowering of Rust/core intrinsics into LLVM IR and optimizer-visible attributes. It is driven by default codegen-test compiler settings.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`, `feature(core_intrinsics)`. Declared items: `fn unchecked_add_signed`, `fn unchecked_add_unsigned`, `fn unchecked_sub_signed`, `fn unchecked_sub_unsigned`, `fn unchecked_mul_signed`, `fn unchecked_mul_unsigned`. Imports: `use std::intrinsics::*`. Checked LLVM symbols include `unchecked_add_signed`, `unchecked_add_unsigned`, `unchecked_sub_signed`, `unchecked_sub_unsigned`, `unchecked_mul_signed`, `unchecked_mul_unsigned`. The test contains 12 FileCheck directives (CHECK-LABEL: 6, CHECK: 6).

## Control Flow

The harness compiles exported or internal functions such as `unchecked_add_signed`, `unchecked_add_unsigned`, `unchecked_sub_signed`, `unchecked_sub_unsigned`, `unchecked_mul_signed`, `unchecked_mul_unsigned`. Notable control-flow constructs or call sites include `unsafe`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments unstable feature gates: core_intrinsics imports: `use std::intrinsics::*` compiler intrinsic declarations from `core`/`std`

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point. It also documents the contract between Rust intrinsic calls and LLVM operations or attributes.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes.

## Test and Build Signals

FileCheck validates 12 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
