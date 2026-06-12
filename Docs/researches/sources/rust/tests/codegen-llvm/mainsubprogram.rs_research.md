# Research: sources/rust/tests/codegen-llvm/mainsubprogram.rs

## Purpose

`sources/rust/tests/codegen-llvm/mainsubprogram.rs` is a Rust `codegen-llvm` test for Rust-to-LLVM codegen behavior covered by the `mainsubprogram` test. Local comments add context: This test depends on a patch that was committed to upstream LLVM before 4.0, formerly backported to the Rust LLVM fork. It is driven by compile flags `-g -C no-prepopulate-passes`; constraints `ignore-apple`; `ignore-wasi`.

## Important APIs and Data Structures

Declared items: `fn main`. Checked LLVM symbols include `main`. The test contains 2 FileCheck directives (CHECK-LABEL: 1, CHECK: 1).

## Control Flow

The harness compiles exported or internal functions such as `main`. The expected behavior is mostly expressed through signatures, attributes, and checked IR patterns. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -g -C no-prepopulate-passes

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It includes an entry-point path so host/runtime setup or whole-program instrumentation can be checked.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. The test depends on a specific optimization-pass shape, so unrelated pass-manager changes can alter the expected IR. Debug-info metadata is version- and target-sensitive and can churn when LLVM metadata schemas change.

## Test and Build Signals

Harness directives: `ignore-apple`; `ignore-wasi`; `compile-flags: -g -C no-prepopulate-passes`. FileCheck validates 2 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
