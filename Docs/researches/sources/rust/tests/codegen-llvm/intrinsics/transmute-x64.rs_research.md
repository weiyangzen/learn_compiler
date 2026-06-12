# Research: sources/rust/tests/codegen-llvm/intrinsics/transmute-x64.rs

## Purpose

`sources/rust/tests/codegen-llvm/intrinsics/transmute-x64.rs` is a Rust `codegen-llvm` test for lowering of Rust/core intrinsics into LLVM IR and optimizer-visible attributes. It is driven by compile flags `-Copt-level=3 -C no-prepopulate-passes`; constraints `only-x86_64 (it's using arch-specific types)`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`. Declared items: `fn check_sse_pair_to_avx`, `fn check_sse_pair_from_avx`. Imports: `use std::arch::x86_64::{__m128, __m128i, __m256i}`, `use std::mem::transmute`. Checked LLVM symbols include `check_sse_pair_to_avx`, `llvm.memcpy.p0.p0.i64`, `check_sse_pair_from_avx`. The test contains 11 FileCheck directives (CHECK-NEXT: 5, CHECK-LABEL: 2, CHECK: 2, CHECK-NOT: 2).

## Control Flow

The harness compiles exported or internal functions such as `check_sse_pair_to_avx`, `check_sse_pair_from_avx`. Notable control-flow constructs or call sites include `unsafe`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -Copt-level=3 -C no-prepopulate-passes imports: `use std::arch::x86_64::{__m128, __m128i, __m256i}`, `use std::mem::transmute`

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point. It also documents the contract between Rust intrinsic calls and LLVM operations or attributes.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. The test depends on a specific optimization-pass shape, so unrelated pass-manager changes can alter the expected IR. High optimization settings make the assertions dependent on successful canonicalization and inlining choices. Target-specific ABI assumptions mean the file must stay aligned with platform data layouts and test constraints.

## Test and Build Signals

Harness directives: `compile-flags: -Copt-level=3 -C no-prepopulate-passes`; `only-x86_64 (it's using arch-specific types)`. FileCheck validates 11 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK`, `CHECK-NOT`, `CHECK-NEXT`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
