# Research: sources/rust/tests/codegen-llvm/meta-filecheck/check-prefix.rs

## Purpose

`sources/rust/tests/codegen-llvm/meta-filecheck/check-prefix.rs` is a Rust `codegen-llvm` test for the codegen test harness FileCheck directive parsing behavior. It is driven by default codegen-test compiler settings.

## Important APIs and Data Structures

Declared items: `fn main`. The test contains 1 FileCheck directives (CHECK: 1).

## Control Flow

The harness compiles exported or internal functions such as `main`. The expected behavior is mostly expressed through signatures, attributes, and checked IR patterns. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It includes an entry-point path so host/runtime setup or whole-program instrumentation can be checked. It exercises the meta layer of the codegen test harness itself rather than only rustc-generated IR.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes.

## Test and Build Signals

FileCheck validates 1 expected IR patterns; representative prefixes are `CHECK`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
