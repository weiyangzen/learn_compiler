# Research: sources/rust/tests/codegen-llvm/integer-cmp.rs

## Purpose

`sources/rust/tests/codegen-llvm/integer-cmp.rs` is a Rust `codegen-llvm` test for integer comparison, overflow, and arithmetic lowering. Local comments add context: This is test for more optimal Ord implementation for integers. See <https://github.com/rust-lang/rust/issues/63758> for more info. It is driven by compile flags `-C opt-level=3 -Zmerge-functions=disabled`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`. Declared items: `fn cmp_signed`, `fn cmp_unsigned`, `fn cmp_char`, `fn cmp_tuple`. Imports: `use std::cmp::Ordering`. Checked LLVM symbols include `cmp_signed`, `llvm.scmp.i8.i64`, `cmp_unsigned`, `llvm.ucmp.i8.i32`, `cmp_char`, `cmp_tuple`, `llvm.ucmp.i8.i16`, `llvm.scmp.i8.i16`. The test contains 10 FileCheck directives (CHECK-LABEL: 4, CHECK: 4, CHECK-DAG: 2).

## Control Flow

The harness compiles exported or internal functions such as `cmp_signed`, `cmp_unsigned`, `cmp_char`, `cmp_tuple`. Notable control-flow constructs or call sites include `for`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -C opt-level=3 -Zmerge-functions=disabled imports: `use std::cmp::Ordering`

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. High optimization settings make the assertions dependent on successful canonicalization and inlining choices.

## Test and Build Signals

Harness directives: `compile-flags: -C opt-level=3 -Zmerge-functions=disabled`. FileCheck validates 10 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK`, `CHECK-DAG`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
