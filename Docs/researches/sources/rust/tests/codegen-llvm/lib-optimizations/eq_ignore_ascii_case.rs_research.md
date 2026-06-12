# Research: sources/rust/tests/codegen-llvm/lib-optimizations/eq_ignore_ascii_case.rs

## Purpose

`sources/rust/tests/codegen-llvm/lib-optimizations/eq_ignore_ascii_case.rs` is a Rust `codegen-llvm` test for standard-library optimization codegen and removal of unnecessary checks or loops. Local comments add context: Ensure that the optimized variant of the function gets auto-vectorized and that the inner helper function is inlined. It is driven by compile flags `-Copt-level=3`; constraints `only-x86_64`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`. Declared items: `fn eq_ignore_ascii_case_autovectorized`. Checked LLVM symbols include `eq_ignore_ascii_case_autovectorized`. The test contains 6 FileCheck directives (CHECK: 3, CHECK-NOT: 2, CHECK-LABEL: 1).

## Control Flow

The harness compiles exported or internal functions such as `eq_ignore_ascii_case_autovectorized`. The expected behavior is mostly expressed through signatures, attributes, and checked IR patterns. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -Copt-level=3

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. High optimization settings make the assertions dependent on successful canonicalization and inlining choices. Target-specific ABI assumptions mean the file must stay aligned with platform data layouts and test constraints.

## Test and Build Signals

Harness directives: `compile-flags: -Copt-level=3`; `only-x86_64`. FileCheck validates 6 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK`, `CHECK-NOT`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
