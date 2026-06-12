# Research: sources/rust/tests/assembly-llvm/x86_64-array-pair-load-store-merge.rs

## Purpose

`sources/rust/tests/assembly-llvm/x86_64-array-pair-load-store-merge.rs` is a assembly-output compiletest fixture. Depending on various codegen choices, this might end up copying a `<2 x i8>`, an `i16`, or two `i8`s. Regardless of those choices, make sure the instructions use (2-byte) words. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `array_copy_2_elements`. The file carries 6 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK-NOT`, `CHECK`, `CHECK-NEXT`; notable checked labels/symbols `array_copy_2_elements`, `byte`, `mov`, `ret`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `array_copy_2_elements`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are Rust compiler test harness, rustc codegen, and LLVM/FileCheck output matching.

## Integration Points

It integrates with the Rust compiletest suite as a assembly comparison case. The symbols `array_copy_2_elements` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: assembly text is sensitive to LLVM instruction selection, register allocation, and target syntax changes; target-specific assumptions must stay aligned with the declared compiletest revisions; negative checks can miss regressions if nearby positive anchors are renamed or removed.

## Test/Build Signals

Compiletest directives include: `assembly-output: emit-asm`; `compile-flags: --crate-type=lib -Copt-level=3 -C llvm-args=-x86-asm-syntax=intel`; `only-x86_64`; `ignore-sgx`; `ignore-apple (manipulates rsp too)`. The file carries 6 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK-NOT`, `CHECK`, `CHECK-NEXT`; notable checked labels/symbols `array_copy_2_elements`, `byte`, `mov`, `ret`. Expected signal is successful rustc assembly emission followed by FileCheck matching on target assembly.
