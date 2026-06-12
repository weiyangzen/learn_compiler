# Research: sources/rust/tests/codegen-llvm/adjustments.rs

## Purpose

`sources/rust/tests/codegen-llvm/adjustments.rs` is a LLVM IR codegen compiletest fixture. Hack to get the correct size for the length part in slices We used to generate an extra alloca and memcpy for the block's trailing expression value, so check that we copy directly to the return value slot We used to generate an extra alloca and memcpy for the function's return value, so check that there's no memcpy (the slice is written to sret_slot element-wise) It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `helper`, `no_op_slice_adjustment`, `no_op_slice_adjustment2`. Crate attributes/features: `crate_type = "lib"`. The file carries 7 FileCheck-style expectation lines; prefixes `CHECK`, `CHECK-LABEL`, `CHECK-NOT`; notable checked labels/symbols `helper`, `no_op_slice_adjustment`, `ret`, `no_op_slice_adjustment2`, `call`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `helper`, `no_op_slice_adjustment`, `no_op_slice_adjustment2`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are Rust compiler test harness, rustc codegen, and LLVM/FileCheck output matching.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `helper`, `no_op_slice_adjustment`, `no_op_slice_adjustment2` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; negative checks can miss regressions if nearby positive anchors are renamed or removed.

## Test/Build Signals

Compiletest directives include: `compile-flags: -C no-prepopulate-passes -Copt-level=0`. The file carries 7 FileCheck-style expectation lines; prefixes `CHECK`, `CHECK-LABEL`, `CHECK-NOT`; notable checked labels/symbols `helper`, `no_op_slice_adjustment`, `ret`, `no_op_slice_adjustment2`, `call`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
