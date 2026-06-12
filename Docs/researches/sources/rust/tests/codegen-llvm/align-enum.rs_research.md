# Research: sources/rust/tests/codegen-llvm/align-enum.rs

## Purpose

`sources/rust/tests/codegen-llvm/align-enum.rs` is a LLVM IR codegen compiletest fixture. This fixture exercises Rust compiler code generation for align enum and checks the emitted output against stable patterns. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `align64`, `nested64`. Types/data structures: `struct Nested64`, `enum Align64`. Crate attributes/features: `crate_type = "lib"`. The file carries 5 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`; notable checked labels/symbols `align64`, `call`, `nested64`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `align64`, `nested64`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are Rust compiler test harness, rustc codegen, and LLVM/FileCheck output matching.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `align64`, `nested64` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change.

## Test/Build Signals

Compiletest directives include: `compile-flags: -C no-prepopulate-passes -Z mir-opt-level=0`. The file carries 5 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`; notable checked labels/symbols `align64`, `call`, `nested64`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
