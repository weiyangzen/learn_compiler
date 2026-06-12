# Research: sources/rust/tests/codegen-llvm/intrinsics/const_eval_select.rs

## Purpose

`sources/rust/tests/codegen-llvm/intrinsics/const_eval_select.rs` is a Rust `codegen-llvm` test for lowering of Rust/core intrinsics into LLVM IR and optimizer-visible attributes. It is driven by compile flags `-C no-prepopulate-passes -Copt-level=0`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`, `feature(const_eval_select)`, `feature(core_intrinsics)`. Declared items: `const fn`, `fn hi`, `fn hey`. Imports: `use std::intrinsics::const_eval_select`. Checked LLVM symbols include `hi`. The test contains 1 FileCheck directives (CHECK: 1).

## Control Flow

The harness compiles exported or internal functions such as `hi`, `hey`. Notable control-flow constructs or call sites include `unsafe`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -C no-prepopulate-passes -Copt-level=0 unstable feature gates: const_eval_select, core_intrinsics imports: `use std::intrinsics::const_eval_select` compiler intrinsic declarations from `core`/`std`

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point. It also documents the contract between Rust intrinsic calls and LLVM operations or attributes.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. The test depends on a specific optimization-pass shape, so unrelated pass-manager changes can alter the expected IR.

## Test and Build Signals

Harness directives: `compile-flags: -C no-prepopulate-passes -Copt-level=0`. FileCheck validates 1 expected IR patterns; representative prefixes are `CHECK`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
