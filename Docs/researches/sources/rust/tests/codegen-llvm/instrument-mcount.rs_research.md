# Research: sources/rust/tests/codegen-llvm/instrument-mcount.rs

## Purpose

`sources/rust/tests/codegen-llvm/instrument-mcount.rs` is a Rust `codegen-llvm` test for Rust-to-LLVM codegen behavior covered by the `instrument-mcount` test. It is driven by compile flags `-Z instrument-mcount -Copt-level=0`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`. Declared items: `fn foo`. The test contains 1 FileCheck directives (CHECK: 1).

## Control Flow

The harness compiles exported or internal functions such as `foo`. The expected behavior is mostly expressed through signatures, attributes, and checked IR patterns. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -Z instrument-mcount -Copt-level=0

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. The test depends on a specific optimization-pass shape, so unrelated pass-manager changes can alter the expected IR.

## Test and Build Signals

Harness directives: `compile-flags: -Z instrument-mcount -Copt-level=0`. FileCheck validates 1 expected IR patterns; representative prefixes are `CHECK`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
