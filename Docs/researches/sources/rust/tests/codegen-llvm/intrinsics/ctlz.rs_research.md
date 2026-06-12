# Research: sources/rust/tests/codegen-llvm/intrinsics/ctlz.rs

## Purpose

`sources/rust/tests/codegen-llvm/intrinsics/ctlz.rs` is a Rust `codegen-llvm` test for lowering of Rust/core intrinsics into LLVM IR and optimizer-visible attributes. It is driven by compile flags `-C no-prepopulate-passes`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`, `feature(core_intrinsics)`. Declared items: `fn ctlz_u16`, `fn ctlz_nzu16`, `fn ctlz_u32`, `fn ctlz_nzu32`, `fn ctlz_u64`, `fn ctlz_nzu64`. Imports: `use std::intrinsics::{ctlz, ctlz_nonzero}`. Checked LLVM symbols include `ctlz_u16`, `llvm.ctlz.i16`, `ctlz_nzu16`, `ctlz_u32`, `llvm.ctlz.i32`, `ctlz_nzu32`, `ctlz_u64`, `llvm.ctlz.i64`, `ctlz_nzu64`. The test contains 20 FileCheck directives (CHECK: 10, CHECK-LABEL: 6, CHECK-NOT: 4).

## Control Flow

The harness compiles exported or internal functions such as `ctlz_u16`, `ctlz_nzu16`, `ctlz_u32`, `ctlz_nzu32`, `ctlz_u64`, `ctlz_nzu64`. Notable control-flow constructs or call sites include `unsafe`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -C no-prepopulate-passes unstable feature gates: core_intrinsics imports: `use std::intrinsics::{ctlz, ctlz_nonzero}` compiler intrinsic declarations from `core`/`std`

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point. It also documents the contract between Rust intrinsic calls and LLVM operations or attributes.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. The test depends on a specific optimization-pass shape, so unrelated pass-manager changes can alter the expected IR.

## Test and Build Signals

Harness directives: `compile-flags: -C no-prepopulate-passes`. FileCheck validates 20 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK`, `CHECK-NOT`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
