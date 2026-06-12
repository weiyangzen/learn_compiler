# Research: sources/rust/tests/codegen-llvm/intrinsics/likely_assert.rs

## Purpose

`sources/rust/tests/codegen-llvm/intrinsics/likely_assert.rs` is a Rust `codegen-llvm` test for lowering of Rust/core intrinsics into LLVM IR and optimizer-visible attributes. Local comments add context: check that assert! and const_assert! emit branch weights It is driven by compile flags `-Copt-level=3`.

## Important APIs and Data Structures

Crate attributes: `feature(panic_internals, const_eval_select, rustc_attrs, core_intrinsics)`, `crate_type = "lib"`. Declared items: `fn test_assert`, `fn test_const_assert`. Checked LLVM symbols include `test_assert`, `test_const_assert`. The test contains 13 FileCheck directives (CHECK: 11, CHECK-LABEL: 2).

## Control Flow

The harness compiles exported or internal functions such as `test_assert`, `test_const_assert`. Notable control-flow constructs or call sites include `assert`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -Copt-level=3 unstable feature gates: panic_internals, const_eval_select, rustc_attrs, core_intrinsics

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point. It also documents the contract between Rust intrinsic calls and LLVM operations or attributes.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. High optimization settings make the assertions dependent on successful canonicalization and inlining choices.

## Test and Build Signals

Harness directives: `compile-flags: -Copt-level=3`. FileCheck validates 13 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
