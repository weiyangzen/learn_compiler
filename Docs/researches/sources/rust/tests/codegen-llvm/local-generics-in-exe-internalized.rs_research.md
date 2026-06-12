# Research: sources/rust/tests/codegen-llvm/local-generics-in-exe-internalized.rs

## Purpose

`sources/rust/tests/codegen-llvm/local-generics-in-exe-internalized.rs` is a Rust `codegen-llvm` test for Rust-to-LLVM codegen behavior covered by the `local-generics-in-exe-internalized` test. Local comments add context: Check that local generics are internalized if they are in the same CGU It is driven by compile flags `-C no-prepopulate-passes -Zshare-generics=yes -Zinline-mir=no`.

## Important APIs and Data Structures

Declared items: `fn foo`, `fn main`. The test contains 3 FileCheck directives (CHECK-NEXT: 2, CHECK-LABEL: 1).

## Control Flow

The harness compiles exported or internal functions such as `foo`, `main`. Notable control-flow constructs or call sites include `if`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -C no-prepopulate-passes -Zshare-generics=yes -Zinline-mir=no

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It includes an entry-point path so host/runtime setup or whole-program instrumentation can be checked.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. The test depends on a specific optimization-pass shape, so unrelated pass-manager changes can alter the expected IR. Debug-info metadata is version- and target-sensitive and can churn when LLVM metadata schemas change.

## Test and Build Signals

Harness directives: `compile-flags: -C no-prepopulate-passes -Zshare-generics=yes -Zinline-mir=no`. FileCheck validates 3 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK-NEXT`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
