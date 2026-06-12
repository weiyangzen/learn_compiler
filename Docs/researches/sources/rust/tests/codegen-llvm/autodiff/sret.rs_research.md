# Research: sources/rust/tests/codegen-llvm/autodiff/sret.rs

## Purpose

`sources/rust/tests/codegen-llvm/autodiff/sret.rs` is a LLVM IR codegen compiletest fixture. This test is almost identical to the scalar.rs one, but we intentionally add a few more floats. `df` would ret `{ f64, f32, f32 }`, but is lowered as an sret. We therefore use this test to verify some of our sret handling. 3*3*2.5 = 22.5 2*x*y = 2*3*2.5 = 15.0 x*x*1 = 3*3 = 9 It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `primal`, `main`. Imports/includes: `std::autodiff::autodiff_reverse`. Crate attributes/features: `feature(autodiff)`. The file carries 12 FileCheck-style expectation lines; prefixes `CHECK`, `CHECK-NEXT`; notable checked labels/symbols `diffeprimal`, `invertstart`, `ret`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `primal`, `main`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are imports/includes `std::autodiff::autodiff_reverse`.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `primal`, `main` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change.

## Test/Build Signals

Compiletest directives include: `compile-flags: -Zautodiff=Enable,NoTT -C opt-level=3  -Clto=fat`; `no-prefer-dynamic`; `needs-enzyme`. The file carries 12 FileCheck-style expectation lines; prefixes `CHECK`, `CHECK-NEXT`; notable checked labels/symbols `diffeprimal`, `invertstart`, `ret`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
