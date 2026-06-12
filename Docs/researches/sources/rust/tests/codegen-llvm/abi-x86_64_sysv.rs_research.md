# Research: sources/rust/tests/codegen-llvm/abi-x86_64_sysv.rs

## Purpose

`sources/rust/tests/codegen-llvm/abi-x86_64_sysv.rs` is a LLVM IR codegen compiletest fixture. This fixture exercises Rust compiler code generation for abi x86 64 sysv and checks the emitted output against stable patterns. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `struct_24_bits`, `struct_48_bits`. Types/data structures: `struct S24`, `struct S48`. Crate attributes/features: `crate_type = "lib"`. The file carries 2 FileCheck-style expectation lines; prefixes `CHECK`; notable checked labels/symbols `i24`, `i48`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `struct_24_bits`, `struct_48_bits`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are Rust compiler test harness, rustc codegen, and LLVM/FileCheck output matching.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `struct_24_bits`, `struct_48_bits` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; target-specific assumptions must stay aligned with the declared compiletest revisions.

## Test/Build Signals

Compiletest directives include: `only-x86_64`; `compile-flags: -C no-prepopulate-passes`. The file carries 2 FileCheck-style expectation lines; prefixes `CHECK`; notable checked labels/symbols `i24`, `i48`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
