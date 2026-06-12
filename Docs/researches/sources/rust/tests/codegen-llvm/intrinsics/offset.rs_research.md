# Research: sources/rust/tests/codegen-llvm/intrinsics/offset.rs

## Purpose

`sources/rust/tests/codegen-llvm/intrinsics/offset.rs` is a Rust `codegen-llvm` test for lowering of Rust/core intrinsics into LLVM IR and optimizer-visible attributes. It is driven by compile flags `-Copt-level=3 -C no-prepopulate-passes`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`, `feature(core_intrinsics)`. Declared items: `fn offset_zst`, `fn offset_isize`, `fn offset_usize`. Imports: `use std::intrinsics::offset`. Checked LLVM symbols include `offset_zst`, `offset_isize`, `offset_usize`. The test contains 12 FileCheck directives (CHECK-LABEL: 3, CHECK-SAME: 3, CHECK: 3, CHECK-NEXT: 2, CHECK-NOT: 1).

## Control Flow

The harness compiles exported or internal functions such as `offset_zst`, `offset_isize`, `offset_usize`. Notable control-flow constructs or call sites include `unsafe`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -Copt-level=3 -C no-prepopulate-passes unstable feature gates: core_intrinsics imports: `use std::intrinsics::offset` compiler intrinsic declarations from `core`/`std`

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point. It also documents the contract between Rust intrinsic calls and LLVM operations or attributes.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. The test depends on a specific optimization-pass shape, so unrelated pass-manager changes can alter the expected IR. High optimization settings make the assertions dependent on successful canonicalization and inlining choices.

## Test and Build Signals

Harness directives: `compile-flags: -Copt-level=3 -C no-prepopulate-passes`. FileCheck validates 12 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK-SAME`, `CHECK-NOT`, `CHECK`, `CHECK-NEXT`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
