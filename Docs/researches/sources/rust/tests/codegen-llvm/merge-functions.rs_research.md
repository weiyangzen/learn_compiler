# Research: sources/rust/tests/codegen-llvm/merge-functions.rs

## Purpose

`sources/rust/tests/codegen-llvm/merge-functions.rs` is a Rust `codegen-llvm` test for Rust-to-LLVM codegen behavior covered by the `merge-functions` test. It is driven by revisions `O Os`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`. Declared items: `fn func1`, `fn func2`. Checked LLVM symbols include `func`. The test contains 1 FileCheck directives (CHECK: 1).

## Control Flow

The harness compiles exported or internal functions such as `func1`, `func2`. The expected behavior is mostly expressed through signatures, attributes, and checked IR patterns. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. High optimization settings make the assertions dependent on successful canonicalization and inlining choices.

## Test and Build Signals

Harness directives: `revisions: O Os`; `[Os] compile-flags: -Copt-level=s`; `[O] compile-flags: -Copt-level=3`. FileCheck validates 1 expected IR patterns; representative prefixes are `CHECK`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
