# Research: sources/rust/tests/codegen-llvm/intrinsics/three_way_compare.rs

## Purpose

`sources/rust/tests/codegen-llvm/intrinsics/three_way_compare.rs` is a Rust `codegen-llvm` test for lowering of Rust/core intrinsics into LLVM IR and optimizer-visible attributes. It is driven by compile flags `-C no-prepopulate-passes`; revisions `DEBUG OPTIM`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`, `feature(core_intrinsics)`. Declared items: `fn signed_cmp`, `fn unsigned_cmp`. Imports: `use std::intrinsics::three_way_compare`. Checked LLVM symbols include `signed_cmp`, `llvm.scmp.i8.i16`, `unsigned_cmp`, `llvm.ucmp.i8.i16`. The test contains 8 FileCheck directives (CHECK-LABEL: 2, CHECK-SAME: 2, CHECK: 2, CHECK-NEXT: 2).

## Control Flow

The harness compiles exported or internal functions such as `signed_cmp`, `unsigned_cmp`. The expected behavior is mostly expressed through signatures, attributes, and checked IR patterns. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -C no-prepopulate-passes unstable feature gates: core_intrinsics imports: `use std::intrinsics::three_way_compare` compiler intrinsic declarations from `core`/`std`

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point. It also documents the contract between Rust intrinsic calls and LLVM operations or attributes.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. The test depends on a specific optimization-pass shape, so unrelated pass-manager changes can alter the expected IR. High optimization settings make the assertions dependent on successful canonicalization and inlining choices.

## Test and Build Signals

Harness directives: `revisions: DEBUG OPTIM`; `[DEBUG] compile-flags: -C opt-level=0`; `[OPTIM] compile-flags: -C opt-level=3`; `compile-flags: -C no-prepopulate-passes`. FileCheck validates 8 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK-SAME`, `CHECK`, `CHECK-NEXT`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
