# Research: sources/rust/tests/codegen-llvm/lifetime_start_end.rs

## Purpose

`sources/rust/tests/codegen-llvm/lifetime_start_end.rs` is a Rust `codegen-llvm` test for Rust-to-LLVM codegen behavior covered by the `lifetime_start_end` test. It is driven by compile flags `-Copt-level=3 -C no-prepopulate-passes -Zmir-opt-level=0`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`. Declared items: `fn test`. Checked LLVM symbols include `test`, `llvm.lifetime.start`, `llvm.lifetime.end`. The test contains 9 FileCheck directives (CHECK: 8, CHECK-LABEL: 1).

## Control Flow

The harness compiles exported or internal functions such as `test`. The expected behavior is mostly expressed through signatures, attributes, and checked IR patterns. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -Copt-level=3 -C no-prepopulate-passes -Zmir-opt-level=0

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. The test depends on a specific optimization-pass shape, so unrelated pass-manager changes can alter the expected IR. High optimization settings make the assertions dependent on successful canonicalization and inlining choices.

## Test and Build Signals

Harness directives: `compile-flags: -Copt-level=3 -C no-prepopulate-passes -Zmir-opt-level=0`. FileCheck validates 9 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
