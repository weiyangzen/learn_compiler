# Research: sources/rust/tests/codegen-llvm/intrinsics/disjoint_bitor.rs

## Purpose

`sources/rust/tests/codegen-llvm/intrinsics/disjoint_bitor.rs` is a Rust `codegen-llvm` test for lowering of Rust/core intrinsics into LLVM IR and optimizer-visible attributes. Local comments add context: This is a separate check because even without any passes, LLVM will fold so it's not an instruction, which can assert in LLVM. It is driven by compile flags `-C no-prepopulate-passes -Z mir-opt-level=0`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`, `feature(core_intrinsics)`. Declared items: `fn disjoint_bitor_signed`, `fn disjoint_bitor_unsigned`, `fn disjoint_bitor_literal`. Imports: `use std::intrinsics::disjoint_bitor`. Checked LLVM symbols include `disjoint_bitor_signed`, `disjoint_bitor_unsigned`, `disjoint_bitor_literal`. The test contains 6 FileCheck directives (CHECK-LABEL: 3, CHECK: 3).

## Control Flow

The harness compiles exported or internal functions such as `disjoint_bitor_signed`, `disjoint_bitor_unsigned`, `disjoint_bitor_literal`. Notable control-flow constructs or call sites include `unsafe`, `assert`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -C no-prepopulate-passes -Z mir-opt-level=0 unstable feature gates: core_intrinsics imports: `use std::intrinsics::disjoint_bitor` compiler intrinsic declarations from `core`/`std`

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point. It also documents the contract between Rust intrinsic calls and LLVM operations or attributes.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. The test depends on a specific optimization-pass shape, so unrelated pass-manager changes can alter the expected IR. High optimization settings make the assertions dependent on successful canonicalization and inlining choices.

## Test and Build Signals

Harness directives: `compile-flags: -C no-prepopulate-passes -Z mir-opt-level=0`. FileCheck validates 6 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
