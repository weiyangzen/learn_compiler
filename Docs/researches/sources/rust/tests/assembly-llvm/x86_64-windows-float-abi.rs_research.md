# Research: sources/rust/tests/assembly-llvm/x86_64-windows-float-abi.rs

## Purpose

`sources/rust/tests/assembly-llvm/x86_64-windows-float-abi.rs` is a assembly-output compiletest fixture. This fixture exercises Rust compiler code generation for x86 64 windows float abi and checks the emitted output against stable patterns. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `second_f16`, `second_f32`, `second_f64`, `second_f128`. Imports/includes: `minicore::*`, `minicore`. Crate attributes/features: `feature(f16, f128)`, `feature(no_core)`, `no_core`, `crate_type = "lib"`. The file carries 12 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`, `CHECK-NEXT`; notable checked labels/symbols `second_f16`, `movaps`, `retq`, `second_f32`, `second_f64`, `second_f128`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `second_f16`, `second_f32`, `second_f64`, `second_f128`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are imports/includes `minicore::*`, `minicore`; the compiletest-provided `minicore` crate; LLVM target components `x86`; targets `x86_64-pc-windows-msvc`.

## Integration Points

It integrates with the Rust compiletest suite as a assembly comparison case. The symbols `second_f16`, `second_f32`, `second_f64`, `second_f128` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: assembly text is sensitive to LLVM instruction selection, register allocation, and target syntax changes; target-specific assumptions must stay aligned with the declared compiletest revisions; unsafe, FFI, or assembly snippets may encode ABI details that are easy to weaken accidentally.

## Test/Build Signals

Compiletest directives include: `assembly-output: emit-asm`; `compile-flags: -Copt-level=3`; `compile-flags: --target x86_64-pc-windows-msvc`; `needs-llvm-components: x86`; `add-minicore`. The file carries 12 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`, `CHECK-NEXT`; notable checked labels/symbols `second_f16`, `movaps`, `retq`, `second_f32`, `second_f64`, `second_f128`. Expected signal is successful rustc assembly emission followed by FileCheck matching on target assembly.
