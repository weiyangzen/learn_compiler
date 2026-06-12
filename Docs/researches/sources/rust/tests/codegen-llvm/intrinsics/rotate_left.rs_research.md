# Research: sources/rust/tests/codegen-llvm/intrinsics/rotate_left.rs

## Purpose

`sources/rust/tests/codegen-llvm/intrinsics/rotate_left.rs` is a Rust `codegen-llvm` test for lowering of Rust/core intrinsics into LLVM IR and optimizer-visible attributes. It is driven by compile flags `-O`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`, `feature(core_intrinsics)`. Declared items: `fn rotate_left_u16`, `fn rotate_left_u32`, `fn rotate_left_u64`. Imports: `use std::intrinsics::rotate_left`. Checked LLVM symbols include `rotate_left_u16`, `llvm.fshl.i16`, `rotate_left_u32`, `llvm.fshl.i32`, `rotate_left_u64`, `llvm.fshl.i64`. The test contains 10 FileCheck directives (CHECK: 5, CHECK-LABEL: 3, CHECK-NOT: 2).

## Control Flow

The harness compiles exported or internal functions such as `rotate_left_u16`, `rotate_left_u32`, `rotate_left_u64`. Notable control-flow constructs or call sites include `unsafe`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -O unstable feature gates: core_intrinsics imports: `use std::intrinsics::rotate_left` compiler intrinsic declarations from `core`/`std`

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point. It also documents the contract between Rust intrinsic calls and LLVM operations or attributes.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes.

## Test and Build Signals

Harness directives: `compile-flags: -O`. FileCheck validates 10 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK`, `CHECK-NOT`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
