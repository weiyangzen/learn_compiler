# Research: sources/rust/tests/codegen-llvm/abi-main-signature-16bit-c-int.rs

## Purpose

`sources/rust/tests/codegen-llvm/abi-main-signature-16bit-c-int.rs` is a LLVM IR codegen compiletest fixture. Checks the signature of the implicitly generated native main() entry point. It must match C's `int main(int, char **)`. This test is for targets with 16bit c_int only. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `main`. The file carries 1 FileCheck-style expectation lines; prefixes `CHECK`; notable checked labels/symbols `main`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `main`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are Rust compiler test harness, rustc codegen, and LLVM/FileCheck output matching.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `main` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; target-specific assumptions must stay aligned with the declared compiletest revisions.

## Test/Build Signals

Compiletest directives include: `revisions: avr msp`; `[avr] only-avr`; `[msp] only-msp430`. The file carries 1 FileCheck-style expectation lines; prefixes `CHECK`; notable checked labels/symbols `main`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
