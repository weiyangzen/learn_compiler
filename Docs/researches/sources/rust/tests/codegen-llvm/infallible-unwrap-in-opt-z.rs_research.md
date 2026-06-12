# Research: sources/rust/tests/codegen-llvm/infallible-unwrap-in-opt-z.rs

## Purpose

`sources/rust/tests/codegen-llvm/infallible-unwrap-in-opt-z.rs` is a Rust `codegen-llvm` test for Rust-to-LLVM codegen behavior covered by the `infallible-unwrap-in-opt-z` test. Local comments add context: From <https://github.com/rust-lang/rust/issues/115463> actual instance has more code. It is driven by compile flags `-C opt-level=z`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`. Declared items: `fn read_up_to_8`, `fn checking_unwrap_expectation`. Checked LLVM symbols include `read_up_to_8`, `checking_unwrap_expectation`. The test contains 4 FileCheck directives (CHECK-LABEL: 2, CHECK-NOT: 1, CHECK: 1).

## Control Flow

The harness compiles exported or internal functions such as `read_up_to_8`, `checking_unwrap_expectation`. Notable control-flow constructs or call sites include `if`, `unwrap`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -C opt-level=z

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes.

## Test and Build Signals

Harness directives: `compile-flags: -C opt-level=z`; `edition: 2021`. FileCheck validates 4 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK-NOT`, `CHECK`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
