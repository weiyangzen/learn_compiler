# Research: sources/rust/tests/codegen-llvm/issues/issue-96497-slice-size-nowrap.rs

## Purpose

`sources/rust/tests/codegen-llvm/issues/issue-96497-slice-size-nowrap.rs` is a Rust `codegen-llvm` test for a regression scenario for a previously reported rustc LLVM-codegen or optimization issue. Local comments add context: This test case checks that LLVM is aware that computing the size of a slice cannot wrap. The possibility of wrapping results in an additional branch when dropping boxed slices It is driven by compile flags `-Copt-level=3`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`. Declared items: `fn simple_size_of_nowrap`, `fn drop_write`, `fn slice_size_plus_2`. Checked LLVM symbols include `simple_size_of_nowrap`, `drop_write`, `slice_size_plus_2`. The test contains 8 FileCheck directives (CHECK-LABEL: 3, CHECK: 3, CHECK-NEXT: 1, CHECK-NOT: 1).

## Control Flow

The harness compiles exported or internal functions such as `simple_size_of_nowrap`, `drop_write`, `slice_size_plus_2`. Notable control-flow constructs or call sites include `if`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -Copt-level=3 allocation types from `alloc`/`std`

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point. Its integration value is preventing regressions in the specific historical optimization/codegen scenario encoded by the file name and checks.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. High optimization settings make the assertions dependent on successful canonicalization and inlining choices. As a regression test, simplifying the Rust source can accidentally stop covering the original failure mode.

## Test and Build Signals

Harness directives: `compile-flags: -Copt-level=3`. FileCheck validates 8 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK`, `CHECK-NEXT`, `CHECK-NOT`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
