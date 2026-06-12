# Research: sources/rust/tests/codegen-llvm/inline-function-args-debug-info.rs

## Purpose

`sources/rust/tests/codegen-llvm/inline-function-args-debug-info.rs` is a Rust `codegen-llvm` test for inlining decisions, inline attributes, and debug-info preservation. Local comments add context: This test checks that debug information includes function argument indexes even if the function gets inlined by MIR inlining. Without function argument indexes, `info args` in gdb won't show It is driven by compile flags `-Zinline-mir=yes -Cdebuginfo=2`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`. Declared items: `fn outer_function`, `fn inner_function`. The test contains 5 FileCheck directives (CHECK: 2, CHECK-SAME: 2, CHECK-NOT: 1).

## Control Flow

The harness compiles exported or internal functions such as `outer_function`, `inner_function`. Notable control-flow constructs or call sites include `for`, `if`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -Zinline-mir=yes -Cdebuginfo=2

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. Debug-info metadata is version- and target-sensitive and can churn when LLVM metadata schemas change.

## Test and Build Signals

Harness directives: `compile-flags: -Zinline-mir=yes -Cdebuginfo=2`; `edition: 2021`. FileCheck validates 5 expected IR patterns; representative prefixes are `CHECK`, `CHECK-SAME`, `CHECK-NOT`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
