# Research: sources/rust/tests/codegen-llvm/intrinsics/ctpop.rs

## Purpose

`sources/rust/tests/codegen-llvm/intrinsics/ctpop.rs` is a Rust `codegen-llvm` test for lowering of Rust/core intrinsics into LLVM IR and optimizer-visible attributes. It is driven by compile flags `-C no-prepopulate-passes`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`, `feature(core_intrinsics)`. Declared items: `fn ctpop_u16`, `fn ctpop_u32`, `fn ctpop_u64`. Imports: `use std::intrinsics::ctpop`. Checked LLVM symbols include `ctpop_u16`, `llvm.ctpop.i16`, `ctpop_u32`, `llvm.ctpop.i32`, `ctpop_u64`, `llvm.ctpop.i64`. The test contains 10 FileCheck directives (CHECK: 5, CHECK-LABEL: 3, CHECK-NOT: 2).

## Control Flow

The harness compiles exported or internal functions such as `ctpop_u16`, `ctpop_u32`, `ctpop_u64`. Notable control-flow constructs or call sites include `unsafe`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -C no-prepopulate-passes unstable feature gates: core_intrinsics imports: `use std::intrinsics::ctpop` compiler intrinsic declarations from `core`/`std`

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point. It also documents the contract between Rust intrinsic calls and LLVM operations or attributes.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. The test depends on a specific optimization-pass shape, so unrelated pass-manager changes can alter the expected IR.

## Test and Build Signals

Harness directives: `compile-flags: -C no-prepopulate-passes`. FileCheck validates 10 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK`, `CHECK-NOT`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
