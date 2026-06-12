# Research: sources/rust/tests/assembly-llvm/x86_64-function-return.rs

## Purpose

`sources/rust/tests/assembly-llvm/x86_64-function-return.rs` is a assembly-output compiletest fixture. Test that the function return is (not) converted into a jump to the thunk when the `-Zfunction-return={keep,thunk-extern}` flag is (not) set. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `foo`. Crate attributes/features: `crate_type = "lib"`. The file carries 1 FileCheck-style expectation lines; prefixes `CHECK-LABEL`; notable checked labels/symbols `foo`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `foo`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are Rust compiler test harness, rustc codegen, and LLVM/FileCheck output matching.

## Integration Points

It integrates with the Rust compiletest suite as a assembly comparison case. The symbols `foo` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: assembly text is sensitive to LLVM instruction selection, register allocation, and target syntax changes; target-specific assumptions must stay aligned with the declared compiletest revisions; unsafe, FFI, or assembly snippets may encode ABI details that are easy to weaken accidentally.

## Test/Build Signals

Compiletest directives include: `revisions: unset keep thunk-extern keep-thunk-extern thunk-extern-keep`; `assembly-output: emit-asm`; `compile-flags: -Copt-level=3`; `[keep] compile-flags: -Zfunction-return=keep`; `[thunk-extern] compile-flags: -Zfunction-return=thunk-extern`; `[keep-thunk-extern] compile-flags: -Zfunction-return=keep -Zfunction-return=thunk-extern`; `[thunk-extern-keep] compile-flags: -Zfunction-return=thunk-extern -Zfunction-return=keep`; `only-x86_64`; `ignore-apple Symbol is called `___x86_return_thunk` (Darwin's extra underscore)`; `ignore-sgx Tests incompatible with LVI mitigations`. The file carries 1 FileCheck-style expectation lines; prefixes `CHECK-LABEL`; notable checked labels/symbols `foo`. Expected signal is successful rustc assembly emission followed by FileCheck matching on target assembly.
