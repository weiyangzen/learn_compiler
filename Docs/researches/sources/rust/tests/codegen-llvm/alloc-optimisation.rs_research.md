# Research: sources/rust/tests/codegen-llvm/alloc-optimisation.rs

## Purpose

`sources/rust/tests/codegen-llvm/alloc-optimisation.rs` is a LLVM IR codegen compiletest fixture. This fixture exercises Rust compiler code generation for alloc optimisation and checks the emitted output against stable patterns. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `alloc_test`. Crate attributes/features: `crate_type = "lib"`. The file carries 5 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK-NEXT`; notable checked labels/symbols `alloc_test`, `start`, `tail`, `ret`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `alloc_test`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are Rust compiler test harness, rustc codegen, and LLVM/FileCheck output matching.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `alloc_test` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change.

## Test/Build Signals

Compiletest directives include: `compile-flags: -Copt-level=3`. The file carries 5 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK-NEXT`; notable checked labels/symbols `alloc_test`, `start`, `tail`, `ret`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
