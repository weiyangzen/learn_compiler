# Research: sources/rust/tests/codegen-llvm/intrinsics/prefetch.rs

## Purpose

`sources/rust/tests/codegen-llvm/intrinsics/prefetch.rs` is a Rust `codegen-llvm` test for lowering of Rust/core intrinsics into LLVM IR and optimizer-visible attributes. It is driven by compile flags `-C no-prepopulate-passes`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`, `feature(core_intrinsics)`. Declared items: `fn check_prefetch_read_data`, `fn check_prefetch_write_data`, `fn check_prefetch_read_instruction`, `fn check_prefetch_write_instruction`. Imports: `use std::intrinsics::{ prefetch_read_data, prefetch_read_instruction, prefetch_write_data, prefetch_write_instruction, }`. Checked LLVM symbols include `llvm.prefetch`. The test contains 16 FileCheck directives (CHECK: 16).

## Control Flow

The harness compiles exported or internal functions such as `check_prefetch_read_data`, `check_prefetch_write_data`, `check_prefetch_read_instruction`, `check_prefetch_write_instruction`. The expected behavior is mostly expressed through signatures, attributes, and checked IR patterns. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -C no-prepopulate-passes unstable feature gates: core_intrinsics imports: `use std::intrinsics::{ prefetch_read_data, prefetch_read_instruction, prefetch_write_data, prefetch_write_instruction, }` compiler intrinsic declarations from `core`/`std`

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point. It also documents the contract between Rust intrinsic calls and LLVM operations or attributes.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. The test depends on a specific optimization-pass shape, so unrelated pass-manager changes can alter the expected IR.

## Test and Build Signals

Harness directives: `compile-flags: -C no-prepopulate-passes`. FileCheck validates 16 expected IR patterns; representative prefixes are `CHECK`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
