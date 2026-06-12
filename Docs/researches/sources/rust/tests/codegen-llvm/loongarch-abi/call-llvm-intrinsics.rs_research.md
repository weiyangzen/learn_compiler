# Research: sources/rust/tests/codegen-llvm/loongarch-abi/call-llvm-intrinsics.rs

## Purpose

`sources/rust/tests/codegen-llvm/loongarch-abi/call-llvm-intrinsics.rs` is a Rust `codegen-llvm` test for LoongArch ABI and LLVM intrinsic codegen. Local comments add context: Ensure that we `call` LLVM intrinsics instead of trying to `invoke` them It is driven by compile flags `-C no-prepopulate-passes`; constraints `only-loongarch64`.

## Important APIs and Data Structures

Crate attributes: `feature(link_llvm_intrinsics)`, `crate_type = "lib"`. Declared items: `struct A`, `fn drop`, `fn sqrt`, `fn do_call`. Checked LLVM symbols include `llvm.sqrt.f32`. The test contains 1 FileCheck directives (CHECK: 1).

## Control Flow

The harness compiles exported or internal functions such as `drop`, `sqrt`, `do_call`. Notable control-flow constructs or call sites include `for`, `unsafe`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -C no-prepopulate-passes unstable feature gates: link_llvm_intrinsics

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. The test depends on a specific optimization-pass shape, so unrelated pass-manager changes can alter the expected IR. Target-specific ABI assumptions mean the file must stay aligned with platform data layouts and test constraints.

## Test and Build Signals

Harness directives: `compile-flags: -C no-prepopulate-passes`; `only-loongarch64`. FileCheck validates 1 expected IR patterns; representative prefixes are `CHECK`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
