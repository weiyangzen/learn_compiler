# Research: sources/rust/tests/codegen-llvm/issues/issue-98678-closure-coroutine.rs

## Purpose

`sources/rust/tests/codegen-llvm/issues/issue-98678-closure-coroutine.rs` is a Rust `codegen-llvm` test for a regression scenario for a previously reported rustc LLVM-codegen or optimization issue. Local comments add context: ignore-tidy-linelength ! This test verifies the accuracy of emitted file and line debuginfo metadata for closures and It is driven by compile flags `--crate-type=lib -Copt-level=0 -Cdebuginfo=2 -Zdebug-info-type-line-numbers=true`; revisions `MSVC NONMSVC`.

## Important APIs and Data Structures

Crate attributes: `feature(coroutines, stmt_expr_attributes)`. Declared items: `fn foo`. Checked LLVM symbols include `LINE`. The test contains 6 FileCheck directives (NONMSVC-DAG: 3, MSVC-DAG: 3).

## Control Flow

The harness compiles exported or internal functions such as `foo`. Notable control-flow constructs or call sites include `for`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: --crate-type=lib -Copt-level=0 -Cdebuginfo=2 -Zdebug-info-type-line-numbers=true unstable feature gates: coroutines, stmt_expr_attributes

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. Its integration value is preventing regressions in the specific historical optimization/codegen scenario encoded by the file name and checks.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. The test depends on a specific optimization-pass shape, so unrelated pass-manager changes can alter the expected IR. Debug-info metadata is version- and target-sensitive and can churn when LLVM metadata schemas change. Target-specific ABI assumptions mean the file must stay aligned with platform data layouts and test constraints. As a regression test, simplifying the Rust source can accidentally stop covering the original failure mode.

## Test and Build Signals

Harness directives: `revisions: MSVC NONMSVC`; `[MSVC] only-msvc`; `[NONMSVC] ignore-msvc`; `compile-flags: --crate-type=lib -Copt-level=0 -Cdebuginfo=2 -Zdebug-info-type-line-numbers=true`. FileCheck validates 6 expected IR patterns; representative prefixes are `NONMSVC-DAG`, `MSVC-DAG`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
