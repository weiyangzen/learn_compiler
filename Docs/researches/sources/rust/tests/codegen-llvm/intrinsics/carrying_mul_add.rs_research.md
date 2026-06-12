# Research: sources/rust/tests/codegen-llvm/intrinsics/carrying_mul_add.rs

## Purpose

`sources/rust/tests/codegen-llvm/intrinsics/carrying_mul_add.rs` is a Rust `codegen-llvm` test for lowering of Rust/core intrinsics into LLVM IR and optimizer-visible attributes. Local comments add context: Note that LLVM seems to sometimes permute the order of arguments to mul and add, so these tests don't check the arguments in the optimized revision. It is driven by compile flags `-C opt-level=1`; revisions `RAW OPT`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`, `feature(core_intrinsics)`, `feature(core_intrinsics_fallbacks)`. Declared items: `fn cma_u8`, `fn cma_u32`, `fn cma_u128`, `fn cma_i128`, `fn fallback_cma_u32`. Imports: `use std::intrinsics::{carrying_mul_add, fallback}`. Checked LLVM symbols include `cma_u8`, `cma_u32`, `cma_u128`, `cma_i128`, `fallback_cma_u32`. The test contains 75 FileCheck directives (CHECK: 42, OPT-DAG: 13, RAW-SAME: 12, CHECK-LABEL: 5, CHECK-SAME: 2, NOT: 1).

## Control Flow

The harness compiles exported or internal functions such as `cma_u8`, `cma_u32`, `cma_u128`, `cma_i128`, `fallback_cma_u32`. Notable control-flow constructs or call sites include `unsafe`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -C opt-level=1 unstable feature gates: core_intrinsics, core_intrinsics_fallbacks imports: `use std::intrinsics::{carrying_mul_add, fallback}` compiler intrinsic declarations from `core`/`std`

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point. It also documents the contract between Rust intrinsic calls and LLVM operations or attributes.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. The test depends on a specific optimization-pass shape, so unrelated pass-manager changes can alter the expected IR.

## Test and Build Signals

Harness directives: `revisions: RAW OPT`; `compile-flags: -C opt-level=1`; `[RAW] compile-flags: -C no-prepopulate-passes`. FileCheck validates 75 expected IR patterns; representative prefixes are `NOT`, `CHECK-LABEL`, `CHECK`, `RAW-SAME`, `CHECK-SAME`, `OPT-DAG`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
