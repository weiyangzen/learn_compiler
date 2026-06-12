# Research: sources/rust/tests/codegen-llvm/mem-replace-big-type.rs

## Purpose

`sources/rust/tests/codegen-llvm/mem-replace-big-type.rs` is a Rust `codegen-llvm` test for Rust-to-LLVM codegen behavior covered by the `mem-replace-big-type` test. Local comments add context: This test ensures that `mem::replace::<T>` only ever calls `@llvm.memcpy` with `size_of::<T>()` as the size, and never goes through any wrapper that It is driven by compile flags `-C no-prepopulate-passes -Zinline-mir=no`; constraints `ignore-std-debug-assertions`; `needs-deterministic-layouts`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`. Declared items: `struct Big`, `fn replace_big`. Checked LLVM symbols include `llvm.memcpy`, `llvm.memcpy.`. The test contains 9 FileCheck directives (CHECK-NOT: 5, CHECK: 2, CHECK-LABEL: 1, CHECK-SAME: 1).

## Control Flow

The harness compiles exported or internal functions such as `replace_big`. Notable control-flow constructs or call sites include `for`, `assert`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -C no-prepopulate-passes -Zinline-mir=no

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. The test depends on a specific optimization-pass shape, so unrelated pass-manager changes can alter the expected IR.

## Test and Build Signals

Harness directives: `compile-flags: -C no-prepopulate-passes -Zinline-mir=no`; `ignore-std-debug-assertions`; `needs-deterministic-layouts`. FileCheck validates 9 expected IR patterns; representative prefixes are `CHECK-NOT`, `CHECK-LABEL`, `CHECK-SAME`, `CHECK`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
