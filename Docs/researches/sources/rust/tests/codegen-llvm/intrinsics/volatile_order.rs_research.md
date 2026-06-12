# Research: sources/rust/tests/codegen-llvm/intrinsics/volatile_order.rs

## Purpose

`sources/rust/tests/codegen-llvm/intrinsics/volatile_order.rs` is a Rust `codegen-llvm` test for lowering of Rust/core intrinsics into LLVM IR and optimizer-visible attributes. It is driven by default codegen-test compiler settings.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`, `feature(core_intrinsics)`. Declared items: `fn test_volatile_order`. Imports: `use std::intrinsics::*`. The test contains 5 FileCheck directives (CHECK: 5).

## Control Flow

The harness compiles exported or internal functions such as `test_volatile_order`. Notable control-flow constructs or call sites include `unsafe`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments unstable feature gates: core_intrinsics imports: `use std::intrinsics::*` compiler intrinsic declarations from `core`/`std` allocation types from `alloc`/`std`

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point. It also documents the contract between Rust intrinsic calls and LLVM operations or attributes.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes.

## Test and Build Signals

FileCheck validates 5 expected IR patterns; representative prefixes are `CHECK`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
