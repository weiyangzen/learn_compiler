# Research: sources/rust/tests/codegen-llvm/mem-replace-simple-type.rs

## Purpose

`sources/rust/tests/codegen-llvm/mem-replace-simple-type.rs` is a Rust `codegen-llvm` test for Rust-to-LLVM codegen behavior covered by the `mem-replace-simple-type` test. Local comments add context: Reason: precondition checks make mem::replace not a candidate for MIR inlining It is driven by compile flags `-Copt-level=3 -C no-prepopulate-passes`; constraints `only-x86_64 (to not worry about usize differing)`; `ignore-std-debug-assertions`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`. Declared items: `fn replace_usize`, `fn replace_ref_str`, `fn replace_short_array_3`, `fn replace_short_array_4`. Checked LLVM symbols include `replace_usize`, `replace_ref_str`, `replace_short_array_3`, `llvm.memcpy.p0.p0.i64`, `replace_short_array_4`. The test contains 28 FileCheck directives (CHECK: 14, CHECK-NOT: 8, CHECK-LABEL: 4, CHECK-SAME: 2).

## Control Flow

The harness compiles exported or internal functions such as `replace_usize`, `replace_ref_str`, `replace_short_array_3`, `replace_short_array_4`. Notable control-flow constructs or call sites include `for`, `assert`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -Copt-level=3 -C no-prepopulate-passes

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. The test depends on a specific optimization-pass shape, so unrelated pass-manager changes can alter the expected IR. High optimization settings make the assertions dependent on successful canonicalization and inlining choices. Target-specific ABI assumptions mean the file must stay aligned with platform data layouts and test constraints.

## Test and Build Signals

Harness directives: `compile-flags: -Copt-level=3 -C no-prepopulate-passes`; `only-x86_64 (to not worry about usize differing)`; `ignore-std-debug-assertions`. FileCheck validates 28 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK-NOT`, `CHECK`, `CHECK-SAME`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
