# Research: sources/rust/tests/codegen-llvm/method-declaration.rs

## Purpose

`sources/rust/tests/codegen-llvm/method-declaration.rs` is a Rust `codegen-llvm` test for Rust-to-LLVM codegen behavior covered by the `method-declaration` test. Local comments add context: Verify that we added a declaration for a method. It is driven by compile flags `-g -Cno-prepopulate-passes`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`. Declared items: `struct Foo`, `fn method`, `fn function`. Checked LLVM symbols include `method`, `function`. The test contains 10 FileCheck directives (CHECK: 3, CHECK-DAG: 3, CHECK-NOT: 2, CHECK-SAME: 2).

## Control Flow

The harness compiles exported or internal functions such as `method`, `function`. Notable control-flow constructs or call sites include `for`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -g -Cno-prepopulate-passes

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. The test depends on a specific optimization-pass shape, so unrelated pass-manager changes can alter the expected IR. Debug-info metadata is version- and target-sensitive and can churn when LLVM metadata schemas change.

## Test and Build Signals

Harness directives: `compile-flags: -g -Cno-prepopulate-passes`. FileCheck validates 10 expected IR patterns; representative prefixes are `CHECK`, `CHECK-DAG`, `CHECK-NOT`, `CHECK-SAME`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
