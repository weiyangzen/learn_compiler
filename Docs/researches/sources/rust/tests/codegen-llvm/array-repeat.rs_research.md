# Research: sources/rust/tests/codegen-llvm/array-repeat.rs

## Purpose

`sources/rust/tests/codegen-llvm/array-repeat.rs` is a LLVM IR codegen compiletest fixture. This fixture exercises Rust compiler code generation for array repeat and checks the emitted output against stable patterns. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `byte_repeat`. Imports/includes: `std::array::repeat`. Crate attributes/features: `crate_type = "lib"`. The file carries 4 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK-NOT`, `CHECK`; notable checked labels/symbols `byte_repeat`, `alloca`, `store`, `memset`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `byte_repeat`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are imports/includes `std::array::repeat`.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `byte_repeat` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; negative checks can miss regressions if nearby positive anchors are renamed or removed.

## Test/Build Signals

Compiletest directives include: `compile-flags: -Copt-level=3`. The file carries 4 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK-NOT`, `CHECK`; notable checked labels/symbols `byte_repeat`, `alloca`, `store`, `memset`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
