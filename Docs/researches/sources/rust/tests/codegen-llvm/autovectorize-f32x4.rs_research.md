# Research: sources/rust/tests/codegen-llvm/autovectorize-f32x4.rs

## Purpose

`sources/rust/tests/codegen-llvm/autovectorize-f32x4.rs` is a LLVM IR codegen compiletest fixture. This fixture exercises Rust compiler code generation for autovectorize f32x4 and checks the emitted output against stable patterns. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `auto_vectorize_direct`, `auto_vectorize_loop`, `auto_vectorize_array_from_fn`. Crate attributes/features: `crate_type = "lib"`. The file carries 15 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`; notable checked labels/symbols `auto_vectorize_direct`, `load`, `fadd`, `store`, `auto_vectorize_loop`, `auto_vectorize_array_from_fn`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `auto_vectorize_direct`, `auto_vectorize_loop`, `auto_vectorize_array_from_fn`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are Rust compiler test harness, rustc codegen, and LLVM/FileCheck output matching.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `auto_vectorize_direct`, `auto_vectorize_loop`, `auto_vectorize_array_from_fn` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; target-specific assumptions must stay aligned with the declared compiletest revisions.

## Test/Build Signals

Compiletest directives include: `compile-flags: -C opt-level=3 -Z merge-functions=disabled`; `only-x86_64`. The file carries 15 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`; notable checked labels/symbols `auto_vectorize_direct`, `load`, `fadd`, `store`, `auto_vectorize_loop`, `auto_vectorize_array_from_fn`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
