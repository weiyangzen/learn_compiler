# Research: sources/rust/tests/assembly-llvm/x86_64-floating-point-clamp.rs

## Purpose

`sources/rust/tests/assembly-llvm/x86_64-floating-point-clamp.rs` is a assembly-output compiletest fixture. Floating-point clamp is designed to be implementable as max+min, so check to make sure that's what it's actually emitting. Set the base cpu explicitly, in case the default has been changed. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `clamp_demo`, `clamp12_demo`. The file carries 9 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`, `CHECK-NEXT`; notable checked labels/symbols `clamp_demo`, `maxss`, `minss`, `clamp12_demo`, `movss`, `ret`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `clamp_demo`, `clamp12_demo`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are Rust compiler test harness, rustc codegen, and LLVM/FileCheck output matching.

## Integration Points

It integrates with the Rust compiletest suite as a assembly comparison case. The symbols `clamp_demo`, `clamp12_demo` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: assembly text is sensitive to LLVM instruction selection, register allocation, and target syntax changes; target-specific assumptions must stay aligned with the declared compiletest revisions.

## Test/Build Signals

Compiletest directives include: `assembly-output: emit-asm`; `compile-flags: --crate-type=lib -Copt-level=3 -C llvm-args=-x86-asm-syntax=intel -C target-cpu=x86-64`; `only-x86_64`; `ignore-sgx`. The file carries 9 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`, `CHECK-NEXT`; notable checked labels/symbols `clamp_demo`, `maxss`, `minss`, `clamp12_demo`, `movss`, `ret`. Expected signal is successful rustc assembly emission followed by FileCheck matching on target assembly.
