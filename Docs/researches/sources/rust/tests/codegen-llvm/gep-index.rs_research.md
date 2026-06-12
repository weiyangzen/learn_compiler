# Research: sources/rust/tests/codegen-llvm/gep-index.rs

## Purpose

`sources/rust/tests/codegen-llvm/gep-index.rs` is a Rust `codegen-llvm` test for Rust-to-LLVM codegen behavior covered by the `gep-index` test. Local comments add context: ! Check that index and offset use the same getelementptr format. It is driven by revisions `NO-OPT OPT`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`. Declared items: `struct Foo`, `fn index_on_struct`, `fn offset_on_struct`, `fn index_on_i32`, `fn offset_on_i32`. Checked LLVM symbols include `index_on_struct`, `offset_on_struct`, `index_on_i32`, `offset_on_i32`. The test contains 8 FileCheck directives (CHECK-LABEL: 4, CHECK: 4).

## Control Flow

The harness compiles exported or internal functions such as `index_on_struct`, `offset_on_struct`, `index_on_i32`, `offset_on_i32`. Notable control-flow constructs or call sites include `unsafe`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. The test depends on a specific optimization-pass shape, so unrelated pass-manager changes can alter the expected IR.

## Test and Build Signals

Harness directives: `revisions: NO-OPT OPT`; `[NO-OPT] compile-flags: -Copt-level=0`; `[OPT] compile-flags: -Copt-level=1`. FileCheck validates 8 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
