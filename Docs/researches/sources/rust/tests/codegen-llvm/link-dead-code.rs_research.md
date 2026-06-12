# Research: sources/rust/tests/codegen-llvm/link-dead-code.rs

## Purpose

`sources/rust/tests/codegen-llvm/link-dead-code.rs` is a Rust `codegen-llvm` test for Rust-to-LLVM codegen behavior covered by the `link-dead-code` test. Local comments add context: This test makes sure that, when -Clink-dead-code is specified, we generate code for functions that would otherwise be skipped. It is driven by compile flags `-Clink-dead-code`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "rlib"`. Declared items: `const fn`, `fn inline_fn`, `fn private_fn`. The test contains 9 FileCheck directives (CHECK-NEXT: 6, CHECK-LABEL: 3).

## Control Flow

The harness compiles exported or internal functions such as `inline_fn`, `private_fn`. Notable control-flow constructs or call sites include `for`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -Clink-dead-code

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes.

## Test and Build Signals

Harness directives: `compile-flags:-Clink-dead-code`. FileCheck validates 9 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK-NEXT`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
