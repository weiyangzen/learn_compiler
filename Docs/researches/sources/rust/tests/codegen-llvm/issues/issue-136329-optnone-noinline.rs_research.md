# Research: sources/rust/tests/codegen-llvm/issues/issue-136329-optnone-noinline.rs

## Purpose

`sources/rust/tests/codegen-llvm/issues/issue-136329-optnone-noinline.rs` is a Rust `codegen-llvm` test for a regression scenario for a previously reported rustc LLVM-codegen or optimization issue. Local comments add context: ! Ensure that `#[optimize(none)]` functions are never inlined It is driven by compile flags `-Copt-level=3`.

## Important APIs and Data Structures

Crate attributes: `feature(optimize_attribute)`. Declared items: `fn foo`, `fn bar`, `fn main`. Checked LLVM symbols include `bar`. The test contains 4 FileCheck directives (CHECK: 3, CHECK-LABEL: 1).

## Control Flow

The harness compiles exported or internal functions such as `foo`, `bar`, `main`. The expected behavior is mostly expressed through signatures, attributes, and checked IR patterns. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -Copt-level=3 unstable feature gates: optimize_attribute

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It includes an entry-point path so host/runtime setup or whole-program instrumentation can be checked. Its integration value is preventing regressions in the specific historical optimization/codegen scenario encoded by the file name and checks.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. High optimization settings make the assertions dependent on successful canonicalization and inlining choices. As a regression test, simplifying the Rust source can accidentally stop covering the original failure mode.

## Test and Build Signals

Harness directives: `compile-flags: -Copt-level=3`. FileCheck validates 4 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
