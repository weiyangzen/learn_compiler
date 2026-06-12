# Research: sources/rust/tests/codegen-llvm/intrinsics/mask.rs

## Purpose

`sources/rust/tests/codegen-llvm/intrinsics/mask.rs` is a Rust `codegen-llvm` test for lowering of Rust/core intrinsics into LLVM IR and optimizer-visible attributes. It is driven by compile flags `-Copt-level=0`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`, `feature(core_intrinsics)`. Declared items: `fn mask_ptr`. Checked LLVM symbols include `mask_ptr`, `llvm.ptrmask.`. The test contains 4 FileCheck directives (CHECK-SAME: 2, CHECK-LABEL: 1, CHECK: 1).

## Control Flow

The harness compiles exported or internal functions such as `mask_ptr`. The expected behavior is mostly expressed through signatures, attributes, and checked IR patterns. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -Copt-level=0 unstable feature gates: core_intrinsics compiler intrinsic declarations from `core`/`std`

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point. It also documents the contract between Rust intrinsic calls and LLVM operations or attributes.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. The test depends on a specific optimization-pass shape, so unrelated pass-manager changes can alter the expected IR.

## Test and Build Signals

Harness directives: `compile-flags: -Copt-level=0`. FileCheck validates 4 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK-SAME`, `CHECK`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
