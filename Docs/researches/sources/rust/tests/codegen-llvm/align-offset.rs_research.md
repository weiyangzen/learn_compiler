# Research: sources/rust/tests/codegen-llvm/align-offset.rs

## Purpose

`sources/rust/tests/codegen-llvm/align-offset.rs` is a LLVM IR codegen compiletest fixture. Since we're offsetting a byte pointer, there's no further fixups Slices are known to be aligned, so we don't need the "maybe -1" path While we can always get a *byte* offset that will work, if the original pointer is unaligned it might be impossible to return an *element* offset that will make it aligned. We want it to be a `select`, not a `br`, so that the assembly will be branchless. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `align8`, `align_to4`, `align_offset_byte_ptr`, `align_offset_word_slice`, `align_offset_word_ptr`. Types/data structures: `struct Align4`. Constants/statics: `u8`, `Align4`. Crate attributes/features: `crate_type = "lib"`. The file carries 31 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`, `CHECK-NOT`; notable checked labels/symbols `align8`, `ret`, `align_to4`, `align_offset_byte_ptr`, `shr`, `div`, `select`, `align_offset_word_slice`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `align8`, `align_to4`, `align_offset_byte_ptr`, `align_offset_word_slice`, `align_offset_word_ptr`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are Rust compiler test harness, rustc codegen, and LLVM/FileCheck output matching.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `align8`, `align_to4`, `align_offset_byte_ptr`, `align_offset_word_slice`, `align_offset_word_ptr` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; unsafe, FFI, or assembly snippets may encode ABI details that are easy to weaken accidentally; negative checks can miss regressions if nearby positive anchors are renamed or removed.

## Test/Build Signals

Compiletest directives include: `compile-flags: -Copt-level=3`. The file carries 31 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`, `CHECK-NOT`; notable checked labels/symbols `align8`, `ret`, `align_to4`, `align_offset_byte_ptr`, `shr`, `div`, `select`, `align_offset_word_slice`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
