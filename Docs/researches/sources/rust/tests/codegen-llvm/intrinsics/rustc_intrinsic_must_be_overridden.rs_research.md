# Research: sources/rust/tests/codegen-llvm/intrinsics/rustc_intrinsic_must_be_overridden.rs

## Purpose

`sources/rust/tests/codegen-llvm/intrinsics/rustc_intrinsic_must_be_overridden.rs` is a Rust `codegen-llvm` test for lowering of Rust/core intrinsics into LLVM IR and optimizer-visible attributes. It is driven by compile flags `-Cno-prepopulate-passes`; revisions `OPT0 OPT1`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`, `feature(core_intrinsics)`. Declared items: `fn size_of_val`. The test contains 1 FileCheck directives (CHECK-NOT: 1).

## Control Flow

The harness compiles exported or internal functions such as `size_of_val`. Notable control-flow constructs or call sites include `unsafe`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -Cno-prepopulate-passes unstable feature gates: core_intrinsics compiler intrinsic declarations from `core`/`std`

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point. It also documents the contract between Rust intrinsic calls and LLVM operations or attributes.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. The test depends on a specific optimization-pass shape, so unrelated pass-manager changes can alter the expected IR.

## Test and Build Signals

Harness directives: `revisions: OPT0 OPT1`; `[OPT0] compile-flags: -Copt-level=0`; `[OPT1] compile-flags: -Copt-level=1`; `compile-flags: -Cno-prepopulate-passes`. FileCheck validates 1 expected IR patterns; representative prefixes are `CHECK-NOT`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
