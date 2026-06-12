# Research: sources/rust/tests/codegen-llvm/inject-autocast.rs

## Purpose

`sources/rust/tests/codegen-llvm/inject-autocast.rs` is a Rust `codegen-llvm` test for Rust-to-LLVM codegen behavior covered by the `inject-autocast` test. It is driven by compile flags `-C opt-level=0 -C target-feature=+kl,+avx512vp2intersect,+avx512vl,+avx512dq,+avxneconvert,+amx-int8`; constraints `only-x86_64`.

## Important APIs and Data Structures

Crate attributes: `feature(link_llvm_intrinsics, abi_unadjusted, simd_ffi, portable_simd, repr_simd)`, `crate_type = "lib"`. Declared items: `struct Bar`, `struct Tile`, `fn struct_autocast`, `fn foo`, `fn struct_with_i1_vector_autocast`, `fn i1_vector_autocast`, `fn bf16_vector_autocast`, `fn amx_autocast`. Imports: `use std::simd::{f32x4, i16x8, i64x2}`. Checked LLVM symbols include `struct_autocast`, `llvm.x86.encodekey128`, `struct_with_i1_vector_autocast`, `llvm.x86.avx512.vp2intersect.q.128`, `i1_vector_autocast`, `llvm.x86.avx512.kadd.b`, `bf16_vector_autocast`, `llvm.x86.vcvtneps2bf16128`, `amx_autocast`, `llvm.x86.cast.vector.to.tile.v1024i8`, `llvm.x86.tdpbuud.internal`, `llvm.x86.cast.tile.to.vector.v1024i8`. The test contains 48 FileCheck directives (CHECK: 43, CHECK-LABEL: 5).

## Control Flow

The harness compiles exported or internal functions such as `struct_autocast`, `foo`, `struct_with_i1_vector_autocast`, `i1_vector_autocast`, `bf16_vector_autocast`, `amx_autocast`. Notable control-flow constructs or call sites include `unsafe`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -C opt-level=0 -C target-feature=+kl,+avx512vp2intersect,+avx512vl,+avx512dq,+avxneconvert,+amx-int8 unstable feature gates: link_llvm_intrinsics, abi_unadjusted, simd_ffi, portable_simd, repr_simd imports: `use std::simd::{f32x4, i16x8, i64x2}` SIMD/vector layout support

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. The test depends on a specific optimization-pass shape, so unrelated pass-manager changes can alter the expected IR. Target-specific ABI assumptions mean the file must stay aligned with platform data layouts and test constraints.

## Test and Build Signals

Harness directives: `compile-flags: -C opt-level=0 -C target-feature=+kl,+avx512vp2intersect,+avx512vl,+avx512dq,+avxneconvert,+amx-int8`; `only-x86_64`. FileCheck validates 48 expected IR patterns; representative prefixes are `CHECK`, `CHECK-LABEL`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
