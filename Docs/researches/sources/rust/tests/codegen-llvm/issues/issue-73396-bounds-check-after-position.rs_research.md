# Research: sources/rust/tests/codegen-llvm/issues/issue-73396-bounds-check-after-position.rs

## Purpose

`sources/rust/tests/codegen-llvm/issues/issue-73396-bounds-check-after-position.rs` is a Rust `codegen-llvm` test for a regression scenario for a previously reported rustc LLVM-codegen or optimization issue. Local comments add context: Make sure no bounds checks are emitted when slicing or indexing with an index from `position()` or `rposition()`. It is driven by compile flags `-Copt-level=3`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`. Declared items: `fn position_slice_to_no_bounds_check`, `fn position_slice_from_no_bounds_check`, `fn position_index_no_bounds_check`, `fn rposition_slice_to_no_bounds_check`, `fn rposition_slice_from_no_bounds_check`, `fn rposition_index_no_bounds_check`. Checked LLVM symbols include `position_slice_to_no_bounds_check`, `position_slice_from_no_bounds_check`, `position_index_no_bounds_check`, `rposition_slice_to_no_bounds_check`, `rposition_slice_from_no_bounds_check`, `rposition_index_no_bounds_check`. The test contains 30 FileCheck directives (CHECK-NOT: 24, CHECK-LABEL: 6).

## Control Flow

The harness compiles exported or internal functions such as `position_slice_to_no_bounds_check`, `position_slice_from_no_bounds_check`, `position_index_no_bounds_check`, `rposition_slice_to_no_bounds_check`, `rposition_slice_from_no_bounds_check`, `rposition_index_no_bounds_check`. Notable control-flow constructs or call sites include `if`, `.iter(`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -Copt-level=3

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point. Its integration value is preventing regressions in the specific historical optimization/codegen scenario encoded by the file name and checks.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. High optimization settings make the assertions dependent on successful canonicalization and inlining choices. As a regression test, simplifying the Rust source can accidentally stop covering the original failure mode.

## Test and Build Signals

Harness directives: `compile-flags: -Copt-level=3`. FileCheck validates 30 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK-NOT`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
