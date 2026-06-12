# Research: sources/rust/tests/codegen-llvm/autovec/dont-shuffle-bswaps-opt2.rs

## Purpose

`sources/rust/tests/codegen-llvm/autovec/dont-shuffle-bswaps-opt2.rs` is a LLVM IR codegen compiletest fixture. This test is paired with the arch-specific -opt3.rs test. The code is from https://github.com/rust-lang/rust/issues/122805. Ensure we do not generate the shufflevector instruction to avoid complicating the code. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `convert`. Crate attributes/features: `crate_type = "lib"`, `no_std`. The file carries 2 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK-NOT`; notable checked labels/symbols `define`, `shufflevector`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `convert`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are Rust compiler test harness, rustc codegen, and LLVM/FileCheck output matching.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `convert` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; unsafe, FFI, or assembly snippets may encode ABI details that are easy to weaken accidentally; negative checks can miss regressions if nearby positive anchors are renamed or removed.

## Test/Build Signals

Compiletest directives include: `compile-flags: -Copt-level=2`. The file carries 2 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK-NOT`; notable checked labels/symbols `define`, `shufflevector`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
