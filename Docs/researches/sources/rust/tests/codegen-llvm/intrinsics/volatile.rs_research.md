# Research: sources/rust/tests/codegen-llvm/intrinsics/volatile.rs

## Purpose

`sources/rust/tests/codegen-llvm/intrinsics/volatile.rs` is a Rust `codegen-llvm` test for lowering of Rust/core intrinsics into LLVM IR and optimizer-visible attributes. It is driven by compile flags `-C no-prepopulate-passes`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`, `feature(core_intrinsics)`. Declared items: `fn volatile_copy_memory`, `fn volatile_copy_nonoverlapping_memory`, `fn volatile_set_memory`, `fn volatile_load`, `fn volatile_store`, `fn unaligned_volatile_load`, `fn unaligned_volatile_store`. Imports: `use std::intrinsics`. Checked LLVM symbols include `volatile_copy_memory`, `volatile_copy_nonoverlapping_memory`, `volatile_set_memory`, `volatile_load`, `volatile_store`, `unaligned_volatile_load`, `unaligned_volatile_store`. The test contains 14 FileCheck directives (CHECK-LABEL: 7, CHECK: 7).

## Control Flow

The harness compiles exported or internal functions such as `volatile_copy_memory`, `volatile_copy_nonoverlapping_memory`, `volatile_set_memory`, `volatile_load`, `volatile_store`, `unaligned_volatile_load`, `unaligned_volatile_store`. Notable control-flow constructs or call sites include `unsafe`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -C no-prepopulate-passes unstable feature gates: core_intrinsics imports: `use std::intrinsics` compiler intrinsic declarations from `core`/`std`

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point. It also documents the contract between Rust intrinsic calls and LLVM operations or attributes.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. The test depends on a specific optimization-pass shape, so unrelated pass-manager changes can alter the expected IR.

## Test and Build Signals

Harness directives: `compile-flags: -C no-prepopulate-passes`. FileCheck validates 14 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
