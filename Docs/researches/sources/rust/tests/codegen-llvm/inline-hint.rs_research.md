# Research: sources/rust/tests/codegen-llvm/inline-hint.rs

## Purpose

`sources/rust/tests/codegen-llvm/inline-hint.rs` is a Rust `codegen-llvm` test for inlining decisions, inline attributes, and debug-info preservation. Local comments add context: Checks that closures, constructors, and shims except for a drop glue receive inline hint by default. It is driven by compile flags `-Cno-prepopulate-passes -Csymbol-mangling-version=v0 -Zinline-mir=no`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`. Declared items: `fn f`, `struct A`. The test contains 10 FileCheck directives (CHECK: 4, CHECK-NEXT: 4, CHECK-NOT: 1, CHECK-SAME: 1).

## Control Flow

The harness compiles exported or internal functions such as `f`. Notable control-flow constructs or call sites include `for`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -Cno-prepopulate-passes -Csymbol-mangling-version=v0 -Zinline-mir=no

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. The test depends on a specific optimization-pass shape, so unrelated pass-manager changes can alter the expected IR.

## Test and Build Signals

Harness directives: `compile-flags: -Cno-prepopulate-passes -Csymbol-mangling-version=v0 -Zinline-mir=no`. FileCheck validates 10 expected IR patterns; representative prefixes are `CHECK`, `CHECK-NEXT`, `CHECK-NOT`, `CHECK-SAME`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
