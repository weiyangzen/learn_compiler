# Research: sources/rust/tests/codegen-llvm/intrinsics/cold_path3.rs

## Purpose

`sources/rust/tests/codegen-llvm/intrinsics/cold_path3.rs` is a Rust `codegen-llvm` test for lowering of Rust/core intrinsics into LLVM IR and optimizer-visible attributes. It is driven by compile flags `-O`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`, `feature(core_intrinsics)`. Declared items: `fn path_a`, `fn path_b`, `fn path_c`, `fn path_d`, `fn test`, `fn test2`. Imports: `use std::intrinsics::cold_path`. Checked LLVM symbols include `test`, `test2`. The test contains 15 FileCheck directives (CHECK: 13, CHECK-LABEL: 2).

## Control Flow

The harness compiles exported or internal functions such as `path_a`, `path_b`, `path_c`, `path_d`, `test`, `test2`. Notable control-flow constructs or call sites include `match`, `unsafe`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -O unstable feature gates: core_intrinsics imports: `use std::intrinsics::cold_path` compiler intrinsic declarations from `core`/`std`

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point. It also documents the contract between Rust intrinsic calls and LLVM operations or attributes.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes.

## Test and Build Signals

Harness directives: `compile-flags: -O`. FileCheck validates 15 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
