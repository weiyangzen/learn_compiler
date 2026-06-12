# Research: sources/rust/tests/codegen-llvm/intrinsics/unlikely.rs

## Purpose

`sources/rust/tests/codegen-llvm/intrinsics/unlikely.rs` is a Rust `codegen-llvm` test for lowering of Rust/core intrinsics into LLVM IR and optimizer-visible attributes. It is driven by compile flags `-Copt-level=3`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`, `feature(core_intrinsics)`. Declared items: `fn path_a`, `fn path_b`, `fn test_unlikely`. Imports: `use std::intrinsics::unlikely`. Checked LLVM symbols include `test_unlikely`. The test contains 8 FileCheck directives (CHECK: 6, CHECK-LABEL: 1, CHECK-NOT: 1).

## Control Flow

The harness compiles exported or internal functions such as `path_a`, `path_b`, `test_unlikely`. Notable control-flow constructs or call sites include `if`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -Copt-level=3 unstable feature gates: core_intrinsics imports: `use std::intrinsics::unlikely` compiler intrinsic declarations from `core`/`std`

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point. It also documents the contract between Rust intrinsic calls and LLVM operations or attributes.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. High optimization settings make the assertions dependent on successful canonicalization and inlining choices.

## Test and Build Signals

Harness directives: `compile-flags: -Copt-level=3`. FileCheck validates 8 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK`, `CHECK-NOT`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
