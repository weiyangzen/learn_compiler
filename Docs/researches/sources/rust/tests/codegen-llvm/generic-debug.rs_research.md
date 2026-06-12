# Research: sources/rust/tests/codegen-llvm/generic-debug.rs

## Purpose

`sources/rust/tests/codegen-llvm/generic-debug.rs` is a Rust `codegen-llvm` test for Rust-to-LLVM codegen behavior covered by the `generic-debug` test. It is driven by compile flags `-g -C no-prepopulate-passes`; constraints `ignore-wasi wasi codegens the main symbol differently`.

## Important APIs and Data Structures

Crate attributes: `allow(dead_code)`, `allow(unused_variables)`, `allow(unused_assignments)`. Declared items: `struct Generic`, `fn main`. Checked LLVM symbols include `main`. The test contains 3 FileCheck directives (CHECK: 2, CHECK-LABEL: 1).

## Control Flow

The harness compiles exported or internal functions such as `main`. The expected behavior is mostly expressed through signatures, attributes, and checked IR patterns. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -g -C no-prepopulate-passes

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It includes an entry-point path so host/runtime setup or whole-program instrumentation can be checked.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. The test depends on a specific optimization-pass shape, so unrelated pass-manager changes can alter the expected IR. Debug-info metadata is version- and target-sensitive and can churn when LLVM metadata schemas change.

## Test and Build Signals

Harness directives: `ignore-wasi wasi codegens the main symbol differently`; `compile-flags: -g -C no-prepopulate-passes`. FileCheck validates 3 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
