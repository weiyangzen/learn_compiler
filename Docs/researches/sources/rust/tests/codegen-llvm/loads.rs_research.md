# Research: sources/rust/tests/codegen-llvm/loads.rs

## Purpose

`sources/rust/tests/codegen-llvm/loads.rs` is a Rust `codegen-llvm` test for Rust-to-LLVM codegen behavior covered by the `loads` test. Local comments add context: loaded raw pointer should not have !nonnull or !align metadata It is driven by compile flags `-C no-prepopulate-passes -Zmir-opt-level=0 -Copt-level=3`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`. Declared items: `struct Bytes`, `enum MyBool`, `struct Align16`, `fn ptr_alignment_helper`, `fn load_ref`, `fn load_ref_higher_alignment`, `fn load_scalar_pair`, `fn load_raw_pointer`, `fn load_box`, `fn load_bool`, `fn load_maybeuninit_bool`, `fn load_enum_bool`, `fn load_maybeuninit_enum_bool`, `fn load_int`, `fn load_nonzero_int`, `fn load_option_nonzero_int`, `fn borrow`, `fn _box`, plus 2 more. Imports: `use std::mem::MaybeUninit`, `use std::num::NonZero`. Checked LLVM symbols include `ptr_alignment_helper`, `load_ref`, `load_ref_higher_alignment`, `load_scalar_pair`, `load_raw_pointer`, `load_box`, `load_bool`, `load_maybeuninit_bool`, `load_enum_bool`, `load_maybeuninit_enum_bool`, `load_int`, `load_nonzero_int`, `load_option_nonzero_int`, `borrow`, plus 1 more. The test contains 40 FileCheck directives (CHECK: 20, CHECK-LABEL: 16, CHECK-DAG: 4).

## Control Flow

The harness compiles exported or internal functions such as `ptr_alignment_helper`, `load_ref`, `load_ref_higher_alignment`, `load_scalar_pair`, `load_raw_pointer`, `load_box`, `load_bool`, `load_maybeuninit_bool`, `load_enum_bool`, `load_maybeuninit_enum_bool`, plus 7 more. The expected behavior is mostly expressed through signatures, attributes, and checked IR patterns. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -C no-prepopulate-passes -Zmir-opt-level=0 -Copt-level=3 imports: `use std::mem::MaybeUninit`, `use std::num::NonZero` allocation types from `alloc`/`std`

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. The test depends on a specific optimization-pass shape, so unrelated pass-manager changes can alter the expected IR. High optimization settings make the assertions dependent on successful canonicalization and inlining choices. Target-specific ABI assumptions mean the file must stay aligned with platform data layouts and test constraints.

## Test and Build Signals

Harness directives: `compile-flags: -C no-prepopulate-passes -Zmir-opt-level=0 -Copt-level=3`. FileCheck validates 40 expected IR patterns; representative prefixes are `CHECK`, `CHECK-LABEL`, `CHECK-DAG`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
