# Research: sources/rust/tests/codegen-llvm/issues/issue-105386-ub-in-debuginfo.rs

## Purpose

`sources/rust/tests/codegen-llvm/issues/issue-105386-ub-in-debuginfo.rs` is a Rust `codegen-llvm` test for a regression scenario for a previously reported rustc LLVM-codegen or optimization issue. Local comments add context: MIR SROA will decompose the closure Check that we do not attempt to load from the spilled arg before it is assigned to It is driven by compile flags `--crate-type=lib -Copt-level=3 -Cdebuginfo=2 -Cno-prepopulate-passes -Zmir-enable-passes=-ScalarReplacementOfAggregates`.

## Important APIs and Data Structures

Crate attributes: `feature(stmt_expr_attributes)`. Declared items: `struct S`, `fn outer_function`. Checked LLVM symbols include `outer_function`, `llvm.lifetime.start`, `llvm.memcpy`. The test contains 7 FileCheck directives (CHECK: 4, CHECK-NOT: 2, CHECK-LABEL: 1).

## Control Flow

The harness compiles exported or internal functions such as `outer_function`. The expected behavior is mostly expressed through signatures, attributes, and checked IR patterns. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: --crate-type=lib -Copt-level=3 -Cdebuginfo=2 -Cno-prepopulate-passes -Zmir-enable-passes=-ScalarReplacementOfAggregates unstable feature gates: stmt_expr_attributes

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. Its integration value is preventing regressions in the specific historical optimization/codegen scenario encoded by the file name and checks.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. The test depends on a specific optimization-pass shape, so unrelated pass-manager changes can alter the expected IR. High optimization settings make the assertions dependent on successful canonicalization and inlining choices. Debug-info metadata is version- and target-sensitive and can churn when LLVM metadata schemas change. As a regression test, simplifying the Rust source can accidentally stop covering the original failure mode.

## Test and Build Signals

Harness directives: `compile-flags: --crate-type=lib -Copt-level=3 -Cdebuginfo=2 -Cno-prepopulate-passes -Zmir-enable-passes=-ScalarReplacementOfAggregates`. FileCheck validates 7 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK`, `CHECK-NOT`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
