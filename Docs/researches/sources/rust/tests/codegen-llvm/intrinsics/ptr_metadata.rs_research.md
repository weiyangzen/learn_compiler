# Research: sources/rust/tests/codegen-llvm/intrinsics/ptr_metadata.rs

## Purpose

`sources/rust/tests/codegen-llvm/intrinsics/ptr_metadata.rs` is a Rust `codegen-llvm` test for lowering of Rust/core intrinsics into LLVM IR and optimizer-visible attributes. It is driven by compile flags `-Copt-level=3 -C no-prepopulate-passes -Z inline-mir`; constraints `only-64bit (so I don't need to worry about usize)`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`, `feature(core_intrinsics)`. Declared items: `fn thin_metadata`, `fn slice_metadata`, `fn dyn_byte_offset`. Imports: `use std::intrinsics::ptr_metadata`. Checked LLVM symbols include `thin_metadata`, `slice_metadata`, `dyn_byte_offset`. The test contains 11 FileCheck directives (CHECK: 6, CHECK-LABEL: 3, CHECK-NEXT: 2).

## Control Flow

The harness compiles exported or internal functions such as `thin_metadata`, `slice_metadata`, `dyn_byte_offset`. Notable control-flow constructs or call sites include `unsafe`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -Copt-level=3 -C no-prepopulate-passes -Z inline-mir unstable feature gates: core_intrinsics imports: `use std::intrinsics::ptr_metadata` compiler intrinsic declarations from `core`/`std`

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point. It also documents the contract between Rust intrinsic calls and LLVM operations or attributes.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. The test depends on a specific optimization-pass shape, so unrelated pass-manager changes can alter the expected IR. High optimization settings make the assertions dependent on successful canonicalization and inlining choices. Target-specific ABI assumptions mean the file must stay aligned with platform data layouts and test constraints.

## Test and Build Signals

Harness directives: `compile-flags: -Copt-level=3 -C no-prepopulate-passes -Z inline-mir`; `only-64bit (so I don't need to worry about usize)`. FileCheck validates 11 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK`, `CHECK-NEXT`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
