# Research: sources/rust/tests/codegen-llvm/autodiff/batched.rs

## Purpose

`sources/rust/tests/codegen-llvm/autodiff/batched.rs` is a LLVM IR codegen compiletest fixture. This test combines two features of Enzyme, automatic differentiation and batching. As such, it is especially prone to breakages. I reduced it therefore to a minimal check matches argument/return types. Based on the original batching author, implementing the batching feature over MLIR instead of LLVM should give significantly more reliable performance. The base ("scalar") case d_square3, without batching. d_square2 It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `square`, `main`. Imports/includes: `std::autodiff::autodiff_forward`. Crate attributes/features: `feature(autodiff)`. The file carries 11 FileCheck-style expectation lines; prefixes `CHECK`, `CHECK-NEXT`; notable checked labels/symbols `fwddiffesquare`, `ret`, `fwddiffe4square`, `fwddiffe4square.`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `square`, `main`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are imports/includes `std::autodiff::autodiff_forward`.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `square`, `main` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change.

## Test/Build Signals

Compiletest directives include: `compile-flags: -Zautodiff=Enable,NoTT,NoPostopt -C opt-level=3  -Clto=fat`; `no-prefer-dynamic`; `needs-enzyme`. The file carries 11 FileCheck-style expectation lines; prefixes `CHECK`, `CHECK-NEXT`; notable checked labels/symbols `fwddiffesquare`, `ret`, `fwddiffe4square`, `fwddiffe4square.`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
