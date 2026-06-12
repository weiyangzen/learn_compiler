# Research: sources/rust/tests/codegen-llvm/int-ptr-int-enum-miscompile.rs

## Purpose

`sources/rust/tests/codegen-llvm/int-ptr-int-enum-miscompile.rs` is a Rust `codegen-llvm` test for Rust-to-LLVM codegen behavior covered by the `int-ptr-int-enum-miscompile` test. Local comments add context: This is a regression test for https://github.com/rust-lang/rust/issues/147265. It is driven by compile flags `-Copt-level=3`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`. Declared items: `fn mk_result`, `fn g`. Checked LLVM symbols include `mk_result`. The test contains 4 FileCheck directives (CHECK-NOT: 2, CHECK-LABEL: 1, CHECK: 1).

## Control Flow

The harness compiles exported or internal functions such as `mk_result`, `g`. Notable control-flow constructs or call sites include `for`, `match`, `unsafe`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -Copt-level=3

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. High optimization settings make the assertions dependent on successful canonicalization and inlining choices.

## Test and Build Signals

Harness directives: `compile-flags: -Copt-level=3`. FileCheck validates 4 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK-NOT`, `CHECK`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
