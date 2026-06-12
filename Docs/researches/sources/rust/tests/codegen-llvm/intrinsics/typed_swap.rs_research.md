# Research: sources/rust/tests/codegen-llvm/intrinsics/typed_swap.rs

## Purpose

`sources/rust/tests/codegen-llvm/intrinsics/typed_swap.rs` is a Rust `codegen-llvm` test for lowering of Rust/core intrinsics into LLVM IR and optimizer-visible attributes. Local comments add context: ignore-tidy-linelength (the memcpy calls get long) OPT3-SAME: !noundef It is driven by compile flags `-C no-prepopulate-passes`; revisions `OPT0 OPT3`; constraints `only-64bit (so I don't need to worry about usize)`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`, `feature(core_intrinsics)`. Declared items: `fn swap_unit`, `fn swap_i32`, `fn swap_pair`, `fn swap_str`, `fn swap_string`. Imports: `use std::intrinsics::typed_swap_nonoverlapping`. Checked LLVM symbols include `swap_unit`, `swap_i32`, `swap_pair`, `llvm.memcpy.p0.p0.i64`, `swap_str`, `swap_string`. The test contains 31 FileCheck directives (CHECK: 14, OPT3-SAME: 6, CHECK-LABEL: 4, CHECK-NOT: 3, CHECK-NEXT: 1, OPT0-NOT: 1).

## Control Flow

The harness compiles exported or internal functions such as `swap_unit`, `swap_i32`, `swap_pair`, `swap_str`, `swap_string`. Notable control-flow constructs or call sites include `unsafe`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -C no-prepopulate-passes unstable feature gates: core_intrinsics imports: `use std::intrinsics::typed_swap_nonoverlapping` compiler intrinsic declarations from `core`/`std`

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point. It also documents the contract between Rust intrinsic calls and LLVM operations or attributes.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. The test depends on a specific optimization-pass shape, so unrelated pass-manager changes can alter the expected IR. High optimization settings make the assertions dependent on successful canonicalization and inlining choices. Target-specific ABI assumptions mean the file must stay aligned with platform data layouts and test constraints.

## Test and Build Signals

Harness directives: `revisions: OPT0 OPT3`; `[OPT0] compile-flags: -Copt-level=0`; `[OPT3] compile-flags: -Copt-level=3`; `compile-flags: -C no-prepopulate-passes`; `only-64bit (so I don't need to worry about usize)`. FileCheck validates 31 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK`, `CHECK-NEXT`, `CHECK-NOT`, `OPT3-SAME`, `OPT0-NOT`, `OPT3-NOT`, `OPT0-LABEL`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
