# Research: sources/rust/tests/codegen-llvm/intrinsics/compare_bytes.rs

## Purpose

`sources/rust/tests/codegen-llvm/intrinsics/compare_bytes.rs` is a Rust `codegen-llvm` test for lowering of Rust/core intrinsics into LLVM IR and optimizer-visible attributes. Local comments add context: INT32: %[[TEMP:.+]] = tail call i32 @memcmp(ptr %a, ptr %b, {{i32|i64}} %n) INT32-NOT: sext It is driven by compile flags `-Copt-level=3`; revisions `INT32 INT16`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`, `feature(core_intrinsics)`. Declared items: `fn bytes_cmp`, `fn bytes_eq`. Imports: `use std::intrinsics::compare_bytes`. Checked LLVM symbols include `bytes_cmp`, `bytes_eq`. The test contains 5 FileCheck directives (CHECK-LABEL: 2, INT32-NOT: 1, CHECK: 1, CHECK-NOT: 1).

## Control Flow

The harness compiles exported or internal functions such as `bytes_cmp`, `bytes_eq`. Notable control-flow constructs or call sites include `unsafe`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -Copt-level=3 unstable feature gates: core_intrinsics imports: `use std::intrinsics::compare_bytes` compiler intrinsic declarations from `core`/`std`

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point. It also documents the contract between Rust intrinsic calls and LLVM operations or attributes.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. High optimization settings make the assertions dependent on successful canonicalization and inlining choices. Target-specific ABI assumptions mean the file must stay aligned with platform data layouts and test constraints.

## Test and Build Signals

Harness directives: `revisions: INT32 INT16`; `compile-flags: -Copt-level=3`; `[INT32] ignore-16bit`; `[INT16] only-16bit`. FileCheck validates 5 expected IR patterns; representative prefixes are `CHECK-LABEL`, `INT32-NOT`, `CHECK`, `CHECK-NOT`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
