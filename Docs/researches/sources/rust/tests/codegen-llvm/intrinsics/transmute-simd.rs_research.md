# Research: sources/rust/tests/codegen-llvm/intrinsics/transmute-simd.rs

## Purpose

`sources/rust/tests/codegen-llvm/intrinsics/transmute-simd.rs` is a Rust `codegen-llvm` test for lowering of Rust/core intrinsics into LLVM IR and optimizer-visible attributes. Local comments add context: These tests use the "C" ABI so that the vectors in question aren't passed and returned though memory (as they are in the "Rust" ABI), which greatly It is driven by compile flags `-Copt-level=3 -C no-prepopulate-passes`; revisions `aarch64 x86_64`; constraints `only-64bit (so I don't need to worry about usize)`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`, `feature(core_intrinsics)`, `feature(portable_simd)`. Declared items: `type PtrX2`, `fn mixed_int`, `fn mixed_float`, `fn float_int_same_lanes`, `fn int_float_same_lanes`, `fn float_int_widen`, `fn int_float_widen`, `fn float_int_narrow`, `fn int_float_narrow`, `fn float_ptr_same_lanes`, `fn ptr_float_same_lanes`, `fn int_ptr_same_lanes`, `fn ptr_int_same_lanes`, `fn float_ptr_widen`, `fn int_ptr_widen`. Imports: `use std::intrinsics::transmute`, `use std::simd::{Simd, f32x4, f64x2, i32x4, i64x2}`. Checked LLVM symbols include `mixed_int`, `mixed_float`, `float_int_same_lanes`, `int_float_same_lanes`, `float_int_widen`, `int_float_widen`, `float_int_narrow`, `int_float_narrow`, `float_ptr_same_lanes`, `llvm.lifetime.start.p0`, `llvm.lifetime.end.p0`, `ptr_float_same_lanes`, `int_ptr_same_lanes`, `ptr_int_same_lanes`, plus 2 more. The test contains 86 FileCheck directives (CHECK: 52, CHECK-NOT: 20, CHECK-LABEL: 14).

## Control Flow

The harness compiles exported or internal functions such as `mixed_int`, `mixed_float`, `float_int_same_lanes`, `int_float_same_lanes`, `float_int_widen`, `int_float_widen`, `float_int_narrow`, `int_float_narrow`, `float_ptr_same_lanes`, `ptr_float_same_lanes`, plus 4 more. Notable control-flow constructs or call sites include `unsafe`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -Copt-level=3 -C no-prepopulate-passes unstable feature gates: core_intrinsics, portable_simd imports: `use std::intrinsics::transmute`, `use std::simd::{Simd, f32x4, f64x2, i32x4, i64x2}` compiler intrinsic declarations from `core`/`std` SIMD/vector layout support

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point. It also documents the contract between Rust intrinsic calls and LLVM operations or attributes.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. The test depends on a specific optimization-pass shape, so unrelated pass-manager changes can alter the expected IR. High optimization settings make the assertions dependent on successful canonicalization and inlining choices. Target-specific ABI assumptions mean the file must stay aligned with platform data layouts and test constraints.

## Test and Build Signals

Harness directives: `compile-flags: -Copt-level=3 -C no-prepopulate-passes`; `only-64bit (so I don't need to worry about usize)`; `revisions: aarch64 x86_64`; `[aarch64] only-aarch64`; `[aarch64] compile-flags: -C target-feature=+neon`; `[x86_64] only-x86_64`; `[x86_64] compile-flags: -C target-feature=+sse2`. FileCheck validates 86 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK-NOT`, `CHECK`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
