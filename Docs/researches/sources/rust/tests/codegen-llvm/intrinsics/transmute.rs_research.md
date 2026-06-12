# Research: sources/rust/tests/codegen-llvm/intrinsics/transmute.rs

## Purpose

`sources/rust/tests/codegen-llvm/intrinsics/transmute.rs` is a Rust `codegen-llvm` test for lowering of Rust/core intrinsics into LLVM IR and optimizer-visible attributes. Local comments add context: Some of these need custom MIR to not get removed by MIR optimizations. It is driven by compile flags `-Copt-level=3 -C no-prepopulate-passes`; constraints `only-64bit (so I don't need to worry about usize)`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`, `feature(core_intrinsics)`, `feature(custom_mir)`, `allow(unreachable_code)`. Declared items: `enum ZstNever`, `struct BigNever`, `struct Scalar64`, `struct Aggregate64`, `struct Aggregate8`, `fn check_bigger_size`, `fn check_smaller_size`, `fn check_smaller_array`, `fn check_bigger_array`, `fn check_to_empty_array`, `fn check_from_empty_array`, `fn check_to_uninhabited`, `fn check_from_uninhabited`, `fn check_intermediate_passthrough`, `fn check_nop_pair`, `fn check_to_newtype`, `fn check_from_newtype`, `fn check_aggregate_to_bool`, plus 33 more. Imports: `use std::intrinsics::mir::*`, `use std::intrinsics::{transmute, transmute_unchecked}`, `use std::mem::MaybeUninit`, `use std::num::NonZero`. Checked LLVM symbols include `check_bigger_size`, `check_smaller_size`, `check_smaller_array`, `check_bigger_array`, `check_to_empty_array`, `check_from_empty_array`, `check_to_uninhabited`, `check_from_uninhabited`, `check_intermediate_passthrough`, `check_nop_pair`, `check_to_newtype`, `check_from_newtype`, `check_aggregate_to_bool`, `check_aggregate_from_bool`, plus 32 more. The test contains 192 FileCheck directives (CHECK: 115, CHECK-LABEL: 42, CHECK-NEXT: 20, CHECK-NOT: 14, CHECK-SAME: 1).

## Control Flow

The harness compiles exported or internal functions such as `check_bigger_size`, `check_smaller_size`, `check_smaller_array`, `check_bigger_array`, `check_to_empty_array`, `check_from_empty_array`, `check_to_uninhabited`, `check_from_uninhabited`, `check_intermediate_passthrough`, `check_nop_pair`, plus 32 more. Notable control-flow constructs or call sites include `unsafe`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -Copt-level=3 -C no-prepopulate-passes unstable feature gates: core_intrinsics, custom_mir imports: `use std::intrinsics::mir::*`, `use std::intrinsics::{transmute, transmute_unchecked}`, `use std::mem::MaybeUninit`, `use std::num::NonZero` compiler intrinsic declarations from `core`/`std` allocation types from `alloc`/`std`

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point. It also documents the contract between Rust intrinsic calls and LLVM operations or attributes.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. The test depends on a specific optimization-pass shape, so unrelated pass-manager changes can alter the expected IR. High optimization settings make the assertions dependent on successful canonicalization and inlining choices. Target-specific ABI assumptions mean the file must stay aligned with platform data layouts and test constraints.

## Test and Build Signals

Harness directives: `compile-flags: -Copt-level=3 -C no-prepopulate-passes`; `only-64bit (so I don't need to worry about usize)`. FileCheck validates 192 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK`, `CHECK-NEXT`, `CHECK-NOT`, `CHECK-SAME`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
