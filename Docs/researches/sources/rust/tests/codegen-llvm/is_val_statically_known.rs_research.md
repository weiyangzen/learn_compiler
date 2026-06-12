# Research: sources/rust/tests/codegen-llvm/is_val_statically_known.rs

## Purpose

`sources/rust/tests/codegen-llvm/is_val_statically_known.rs` is a Rust `codegen-llvm` test for Rust-to-LLVM codegen behavior covered by the `is_val_statically_known` test. It is driven by compile flags `--crate-type=lib -Zmerge-functions=disabled -Copt-level=3`.

## Important APIs and Data Structures

Crate attributes: `feature(core_intrinsics)`, `feature(f16, f128)`. Declared items: `struct A`, `enum B`, `fn _u32`, `fn _u32_true`, `fn _u32_false`, `fn _bool`, `fn _bool_true`, `fn _bool_false`, `fn _iref`, `fn _iref_borrow`, `fn _iref_arg`, `fn _slice_ref`, `fn _slice_ref_borrow`, `fn _slice_ref_arg`, `fn _f16`, `fn _f16_true`, `fn _f16_false`, `fn _f32`, plus 8 more. Imports: `use std::intrinsics::is_val_statically_known`. Checked LLVM symbols include `_u32_true`, `_u32_false`, `_bool_true`, `_bool_false`, `_iref_borrow`, `_iref_arg`, `_slice_ref_borrow`, `_slice_ref_arg`, `_f16_true`, `_f16_false`, `_f32_true`, `_f32_false`, `_f64_true`, `_f64_false`, plus 2 more. The test contains 32 FileCheck directives (CHECK-LABEL: 16, CHECK: 16).

## Control Flow

The harness compiles exported or internal functions such as `_u32`, `_u32_true`, `_u32_false`, `_bool`, `_bool_true`, `_bool_false`, `_iref`, `_iref_borrow`, `_iref_arg`, `_slice_ref`, plus 14 more. Notable control-flow constructs or call sites include `if`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: --crate-type=lib -Zmerge-functions=disabled -Copt-level=3 unstable feature gates: core_intrinsics, f16, f128 imports: `use std::intrinsics::is_val_statically_known` compiler intrinsic declarations from `core`/`std`

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. High optimization settings make the assertions dependent on successful canonicalization and inlining choices.

## Test and Build Signals

Harness directives: `compile-flags: --crate-type=lib -Zmerge-functions=disabled -Copt-level=3`. FileCheck validates 32 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
