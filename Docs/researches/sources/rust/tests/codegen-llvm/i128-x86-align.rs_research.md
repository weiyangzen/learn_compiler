# Research: sources/rust/tests/codegen-llvm/i128-x86-align.rs

## Purpose

`sources/rust/tests/codegen-llvm/i128-x86-align.rs` is a Rust `codegen-llvm` test for 128-bit integer ABI alignment and call-convention lowering. Local comments add context: On LLVM 17 and earlier LLVM's own data layout specifies that i128 has 8 byte alignment, while rustc wants it to have 16 byte alignment. This test checks that we handle this It is driven by compile flags `-Copt-level=3 -C no-prepopulate-passes --crate-type=lib`; constraints `only-x86_64`.

## Important APIs and Data Structures

Crate attributes: `feature(core_intrinsics)`. Declared items: `struct ScalarPair`, `fn load`, `fn store`, `fn alloca`, `fn load_volatile`, `fn transmute`, `struct Struct`, `fn store_struct`. Checked LLVM symbols include `load`, `store`, `alloca`, `load_volatile`, `transmute`, `store_struct`, `llvm.memcpy.p0.p0.i64`. The test contains 50 FileCheck directives (CHECK-NEXT: 20, CHECK-SAME: 15, CHECK: 9, CHECK-LABEL: 6).

## Control Flow

The harness compiles exported or internal functions such as `load`, `store`, `alloca`, `load_volatile`, `transmute`, `store_struct`. Notable control-flow constructs or call sites include `while`, `unsafe`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -Copt-level=3 -C no-prepopulate-passes --crate-type=lib unstable feature gates: core_intrinsics compiler intrinsic declarations from `core`/`std`

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. The test depends on a specific optimization-pass shape, so unrelated pass-manager changes can alter the expected IR. High optimization settings make the assertions dependent on successful canonicalization and inlining choices. Target-specific ABI assumptions mean the file must stay aligned with platform data layouts and test constraints.

## Test and Build Signals

Harness directives: `only-x86_64`; `compile-flags: -Copt-level=3 -C no-prepopulate-passes --crate-type=lib`. FileCheck validates 50 expected IR patterns; representative prefixes are `CHECK`, `CHECK-LABEL`, `CHECK-SAME`, `CHECK-NEXT`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
