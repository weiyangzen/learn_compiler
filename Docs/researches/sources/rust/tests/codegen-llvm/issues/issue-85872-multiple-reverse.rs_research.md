# Research: sources/rust/tests/codegen-llvm/issues/issue-85872-multiple-reverse.rs

## Purpose

`sources/rust/tests/codegen-llvm/issues/issue-85872-multiple-reverse.rs` is a Rust `codegen-llvm` test for a regression scenario for a previously reported rustc LLVM-codegen or optimization issue. It is driven by compile flags `-Copt-level=3`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`. Declared items: `fn u16_be_to_arch`, `fn u32_be_to_arch`. Checked LLVM symbols include `u16_be_to_arch`, `llvm.bswap.i16`, `u32_be_to_arch`, `llvm.bswap.i32`. The test contains 4 FileCheck directives (CHECK-LABEL: 2, CHECK: 2).

## Control Flow

The harness compiles exported or internal functions such as `u16_be_to_arch`, `u32_be_to_arch`. The expected behavior is mostly expressed through signatures, attributes, and checked IR patterns. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -Copt-level=3

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point. Its integration value is preventing regressions in the specific historical optimization/codegen scenario encoded by the file name and checks.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. High optimization settings make the assertions dependent on successful canonicalization and inlining choices. As a regression test, simplifying the Rust source can accidentally stop covering the original failure mode.

## Test and Build Signals

Harness directives: `compile-flags: -Copt-level=3`. FileCheck validates 4 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
