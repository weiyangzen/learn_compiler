# Research: sources/rust/tests/codegen-llvm/inlining-target-feature-differences.rs

## Purpose

`sources/rust/tests/codegen-llvm/inlining-target-feature-differences.rs` is a Rust `codegen-llvm` test for inlining decisions, inline attributes, and debug-info preservation. It is driven by constraints `only-arm`; `ignore-backends: gcc`.

## Important APIs and Data Structures

Crate attributes: `feature(arm_target_feature)`, `crate_type = "lib"`, `no_std`. Declared items: `fn callee_neon`, `fn caller_neon`. Checked LLVM symbols include `caller_neon`. The test contains 2 FileCheck directives (CHECK-LABEL: 1, CHECK: 1).

## Control Flow

The harness compiles exported or internal functions such as `callee_neon`, `caller_neon`. The expected behavior is mostly expressed through signatures, attributes, and checked IR patterns. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments unstable feature gates: arm_target_feature target-feature-specific codegen

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. Target-specific ABI assumptions mean the file must stay aligned with platform data layouts and test constraints.

## Test and Build Signals

Harness directives: `only-arm`; `ignore-backends: gcc`. FileCheck validates 2 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
