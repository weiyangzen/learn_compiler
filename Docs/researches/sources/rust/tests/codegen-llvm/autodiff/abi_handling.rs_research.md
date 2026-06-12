# Research: sources/rust/tests/codegen-llvm/autodiff/abi_handling.rs

## Purpose

`sources/rust/tests/codegen-llvm/autodiff/abi_handling.rs` is a LLVM IR codegen compiletest fixture. This test checks that Rust types are lowered to LLVM-IR types in a way we expect and Enzyme can handle. We explicitly check release mode to ensure that LLVM's O3 pipeline doesn't rewrite function signatures into forms that Enzyme can't process correctly. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `square`, `f1`, `f2`, `f3`, `f4`, `f5`, `f6`, `f7`, `main`. Types/data structures: `struct Input`, `struct Wrapper`, `struct NestedInput`. Constants/statics: `Y`. Imports/includes: `std::autodiff::{autodiff_forward, autodiff_reverse}`. Crate attributes/features: `feature(autodiff)`. The file carries 28 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK-NEXT`; notable checked labels/symbols `Function`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `square`, `f1`, `f2`, `f3`, `f4`, `f5`, `f6`, `f7`, `main`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are imports/includes `std::autodiff::{autodiff_forward, autodiff_reverse}`.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `square`, `f1`, `f2`, `f3`, `f4`, `f5` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change.

## Test/Build Signals

Compiletest directives include: `revisions: debug release`; `[debug] compile-flags: -Zautodiff=Enable,NoTT -C opt-level=0 -Clto=fat`; `[release] compile-flags: -Zautodiff=Enable,NoTT -C opt-level=3 -Clto=fat`; `no-prefer-dynamic`; `needs-enzyme`. The file carries 28 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK-NEXT`; notable checked labels/symbols `Function`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
