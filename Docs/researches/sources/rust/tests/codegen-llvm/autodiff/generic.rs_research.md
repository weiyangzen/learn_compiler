# Research: sources/rust/tests/codegen-llvm/autodiff/generic.rs

## Purpose

`sources/rust/tests/codegen-llvm/autodiff/generic.rs` is a LLVM IR codegen compiletest fixture. Here we verify that the function `square` can be differentiated over f64. This is interesting to test, since the user never calls `square` with f64, so on it's own rustc would have no reason to monomorphize it that way. However, Enzyme needs the f64 version of `square` in order to be able to differentiate it, so we have logic to enforce the monomorphization. Here, we test this logic. Ensure that `d_square::<f32>` code is generated Ensure that `d_square::<f64>` code is generated even if `square::<f64>` was never. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `square`, `main`. Imports/includes: `std::autodiff::autodiff_reverse`. Crate attributes/features: `feature(autodiff)`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `square`, `main`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are imports/includes `std::autodiff::autodiff_reverse`.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `square`, `main` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change.

## Test/Build Signals

Compiletest directives include: `compile-flags: -Zautodiff=Enable -Zautodiff=NoPostopt -C opt-level=3 -Clto=fat`; `no-prefer-dynamic`; `needs-enzyme`; `revisions: F32 F64 Main`. The file carries 12 FileCheck-style expectation lines; prefixes `F32-LABEL`, `F32-NEXT`, `F32-NOT`, `F32`, `F64-LABEL`, `F64-NEXT`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
