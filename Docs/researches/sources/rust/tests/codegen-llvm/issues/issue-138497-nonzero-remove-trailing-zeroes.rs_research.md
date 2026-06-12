# Research: sources/rust/tests/codegen-llvm/issues/issue-138497-nonzero-remove-trailing-zeroes.rs

## Purpose

`sources/rust/tests/codegen-llvm/issues/issue-138497-nonzero-remove-trailing-zeroes.rs` is a Rust `codegen-llvm` test for a regression scenario for a previously reported rustc LLVM-codegen or optimization issue. Local comments add context: ! This test checks that removing trailing zeroes from a `NonZero`, ! then creating a new `NonZero` from the result does not panic. It is driven by compile flags `-O -Zmerge-functions=disabled`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`. Declared items: `fn remove_trailing_zeros`. Imports: `use std::num::NonZero`. Checked LLVM symbols include `remove_trailing_zeros`, `llvm.cttz.i8`. The test contains 4 FileCheck directives (CHECK-NEXT: 2, CHECK-LABEL: 1, CHECK: 1).

## Control Flow

The harness compiles exported or internal functions such as `remove_trailing_zeros`. Notable control-flow constructs or call sites include `unwrap`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -O -Zmerge-functions=disabled imports: `use std::num::NonZero`

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point. Its integration value is preventing regressions in the specific historical optimization/codegen scenario encoded by the file name and checks.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. As a regression test, simplifying the Rust source can accidentally stop covering the original failure mode.

## Test and Build Signals

Harness directives: `compile-flags: -O -Zmerge-functions=disabled`. FileCheck validates 4 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK`, `CHECK-NEXT`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
