# Research: sources/rust/tests/codegen-llvm/bpf-allows-unaligned.rs

## Purpose

`sources/rust/tests/codegen-llvm/bpf-allows-unaligned.rs` is a LLVM IR codegen compiletest fixture. This fixture exercises Rust compiler code generation for bpf allows unaligned and checks the emitted output against stable patterns. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `foo`. Crate attributes/features: `crate_type = "lib"`, `feature(bpf_target_feature)`, `no_std`, `target_feature(enable = "allows-misaligned-mem-access")`. The file carries 1 FileCheck-style expectation lines; prefixes `CHECK`; notable checked labels/symbols `foo`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `foo`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are Rust compiler test harness, rustc codegen, and LLVM/FileCheck output matching.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `foo` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; target-specific assumptions must stay aligned with the declared compiletest revisions; unsafe, FFI, or assembly snippets may encode ABI details that are easy to weaken accidentally.

## Test/Build Signals

Compiletest directives include: `only-bpf`. The file carries 1 FileCheck-style expectation lines; prefixes `CHECK`; notable checked labels/symbols `foo`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
