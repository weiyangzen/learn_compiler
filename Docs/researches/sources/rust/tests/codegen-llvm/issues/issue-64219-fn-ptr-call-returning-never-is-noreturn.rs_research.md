# Research: sources/rust/tests/codegen-llvm/issues/issue-64219-fn-ptr-call-returning-never-is-noreturn.rs

## Purpose

`sources/rust/tests/codegen-llvm/issues/issue-64219-fn-ptr-call-returning-never-is-noreturn.rs` is a Rust `codegen-llvm` test for a regression scenario for a previously reported rustc LLVM-codegen or optimization issue. Local comments add context: ! Test for https://github.com/rust-lang/rust/issues/64219 ! Check if `noreturn` attribute is applied on calls to It is driven by default codegen-test compiler settings.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`. Declared items: `static FOO`, `fn foo`. Checked LLVM symbols include `foo`. The test contains 4 FileCheck directives (CHECK: 2, CHECK-LABEL: 1, CHECK-SAME: 1).

## Control Flow

The harness compiles exported or internal functions such as `foo`. Notable control-flow constructs or call sites include `for`, `if`, `unsafe`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point. Its integration value is preventing regressions in the specific historical optimization/codegen scenario encoded by the file name and checks.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. As a regression test, simplifying the Rust source can accidentally stop covering the original failure mode.

## Test and Build Signals

FileCheck validates 4 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK`, `CHECK-SAME`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
