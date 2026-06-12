# Research: sources/rust/tests/codegen-llvm/inline-debuginfo.rs

## Purpose

`sources/rust/tests/codegen-llvm/inline-debuginfo.rs` is a Rust `codegen-llvm` test for inlining decisions, inline attributes, and debug-info preservation. It is driven by compile flags `-Copt-level=3 -g`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "rlib"`. Declared items: `fn callee`, `fn caller`. The test contains 3 FileCheck directives (CHECK: 2, CHECK-LABEL: 1).

## Control Flow

The harness compiles exported or internal functions such as `callee`, `caller`. The expected behavior is mostly expressed through signatures, attributes, and checked IR patterns. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -Copt-level=3 -g

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. High optimization settings make the assertions dependent on successful canonicalization and inlining choices. Debug-info metadata is version- and target-sensitive and can churn when LLVM metadata schemas change.

## Test and Build Signals

Harness directives: `compile-flags: -Copt-level=3 -g`. FileCheck validates 3 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
