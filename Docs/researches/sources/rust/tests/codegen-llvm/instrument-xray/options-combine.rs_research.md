# Research: sources/rust/tests/codegen-llvm/instrument-xray/options-combine.rs

## Purpose

`sources/rust/tests/codegen-llvm/instrument-xray/options-combine.rs` is a Rust `codegen-llvm` test for XRay instrumentation attributes and command-line option interaction. Local comments add context: Checks that `-Z instrument-xray` options can be specified multiple times. It is driven by compile flags `-Z instrument-xray=skip-exit -Copt-level=0`; `-Z instrument-xray=instruction-threshold=123 -Copt-level=0`; `-Z instrument-xray=instruction-threshold=456 -Copt-level=0`; constraints `needs-xray`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`. Declared items: `fn function`. The test contains 2 FileCheck directives (CHECK: 1, CHECK-NOT: 1).

## Control Flow

The harness compiles exported or internal functions such as `function`. The expected behavior is mostly expressed through signatures, attributes, and checked IR patterns. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -Z instrument-xray=skip-exit -Copt-level=0; -Z instrument-xray=instruction-threshold=123 -Copt-level=0; -Z instrument-xray=instruction-threshold=456 -Copt-level=0

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. The test depends on a specific optimization-pass shape, so unrelated pass-manager changes can alter the expected IR.

## Test and Build Signals

Harness directives: `needs-xray`; `compile-flags: -Z instrument-xray=skip-exit -Copt-level=0`; `compile-flags: -Z instrument-xray=instruction-threshold=123 -Copt-level=0`; `compile-flags: -Z instrument-xray=instruction-threshold=456 -Copt-level=0`. FileCheck validates 2 expected IR patterns; representative prefixes are `CHECK`, `CHECK-NOT`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
