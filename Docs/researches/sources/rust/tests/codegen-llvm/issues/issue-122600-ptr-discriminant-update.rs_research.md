# Research: sources/rust/tests/codegen-llvm/issues/issue-122600-ptr-discriminant-update.rs

## Purpose

`sources/rust/tests/codegen-llvm/issues/issue-122600-ptr-discriminant-update.rs` is a Rust `codegen-llvm` test for a regression scenario for a previously reported rustc LLVM-codegen or optimization issue. Local comments add context: The bug here was that it was loading and storing the whole value. It's ok for it to load the discriminant, It is driven by compile flags `-Copt-level=3`; revisions `new old`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`. Declared items: `enum State`, `fn update`. Checked LLVM symbols include `update`. The test contains 16 FileCheck directives (CHECK-NOT: 13, CHECK: 2, CHECK-LABEL: 1).

## Control Flow

The harness compiles exported or internal functions such as `update`. Notable control-flow constructs or call sites include `for`, `unsafe`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -Copt-level=3

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point. Its integration value is preventing regressions in the specific historical optimization/codegen scenario encoded by the file name and checks.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. High optimization settings make the assertions dependent on successful canonicalization and inlining choices. As a regression test, simplifying the Rust source can accidentally stop covering the original failure mode.

## Test and Build Signals

Harness directives: `compile-flags: -Copt-level=3`; `revisions: new old`; `[old] max-llvm-major-version: 21`; `[new] min-llvm-version: 22`. FileCheck validates 16 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK-NOT`, `CHECK`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
