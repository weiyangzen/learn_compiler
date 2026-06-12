# Research: sources/rust/tests/codegen-llvm/autodiff/scalar.rs

## Purpose

`sources/rust/tests/codegen-llvm/autodiff/scalar.rs` is a LLVM IR codegen compiletest fixture. This fixture exercises automatic differentiation code generation for scalar and checks the generated LLVM IR contracts. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `square`, `main`. Imports/includes: `std::autodiff::autodiff_reverse`. Crate attributes/features: `feature(autodiff)`. The file carries 9 FileCheck-style expectation lines; prefixes `CHECK`, `CHECK-NEXT`; notable checked labels/symbols `diffesquare`, `invertstart`, `store`, `ret`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `square`, `main`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are imports/includes `std::autodiff::autodiff_reverse`.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `square`, `main` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change.

## Test/Build Signals

Compiletest directives include: `compile-flags: -Zautodiff=Enable,NoTT -C opt-level=3  -Clto=fat`; `no-prefer-dynamic`; `needs-enzyme`. The file carries 9 FileCheck-style expectation lines; prefixes `CHECK`, `CHECK-NEXT`; notable checked labels/symbols `diffesquare`, `invertstart`, `store`, `ret`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
