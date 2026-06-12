# Research: sources/rust/tests/codegen-llvm/autodiff/typetree.rs

## Purpose

`sources/rust/tests/codegen-llvm/autodiff/typetree.rs` is a LLVM IR codegen compiletest fixture. Test that basic autodiff still works with our TypeTree infrastructure The derivative function should be generated normally It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `simple`, `main`. Imports/includes: `std::autodiff::autodiff_reverse`. Crate attributes/features: `feature(autodiff)`. The file carries 4 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`; notable checked labels/symbols `simple`, `fmul`, `diffesimple`, `fadd`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `simple`, `main`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are imports/includes `std::autodiff::autodiff_reverse`.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `simple`, `main` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change.

## Test/Build Signals

Compiletest directives include: `compile-flags: -Zautodiff=Enable -C opt-level=3 -Clto=fat`; `no-prefer-dynamic`; `needs-enzyme`. The file carries 4 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`; notable checked labels/symbols `simple`, `fmul`, `diffesimple`, `fadd`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
