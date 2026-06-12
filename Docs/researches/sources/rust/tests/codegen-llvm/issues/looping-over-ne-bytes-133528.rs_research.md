# Research: sources/rust/tests/codegen-llvm/issues/looping-over-ne-bytes-133528.rs

## Purpose

`sources/rust/tests/codegen-llvm/issues/looping-over-ne-bytes-133528.rs` is a Rust `codegen-llvm` test for a regression scenario for a previously reported rustc LLVM-codegen or optimization issue. Local comments add context: Ensure the function is properly optimized In the issue #133528, the function was not getting optimized It is driven by compile flags `-Copt-level=3`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`. Declared items: `fn looping_over_ne_bytes`. Checked LLVM symbols include `looping_over_ne_bytes`. The test contains 3 FileCheck directives (CHECK-LABEL: 1, CHECK: 1, CHECK-NEXT: 1).

## Control Flow

The harness compiles exported or internal functions such as `looping_over_ne_bytes`. Notable control-flow constructs or call sites include `.iter(`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -Copt-level=3

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point. Its integration value is preventing regressions in the specific historical optimization/codegen scenario encoded by the file name and checks.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. High optimization settings make the assertions dependent on successful canonicalization and inlining choices. As a regression test, simplifying the Rust source can accidentally stop covering the original failure mode.

## Test and Build Signals

Harness directives: `compile-flags: -Copt-level=3`. FileCheck validates 3 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK`, `CHECK-NEXT`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
