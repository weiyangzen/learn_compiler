# Research: sources/rust/tests/codegen-llvm/asm/goto.rs

## Purpose

`sources/rust/tests/codegen-llvm/asm/goto.rs` is a LLVM IR codegen compiletest fixture. This fixture exercises inline or global assembly lowering for goto and checks the emitted LLVM IR constraints or assembly integration. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `asm_goto`, `asm_goto_with_outputs`, `asm_goto_with_outputs_use_in_label`, `asm_goto_noreturn`, `asm_goto_noreturn_with_outputs`. Imports/includes: `std::arch::asm`. Crate attributes/features: `crate_type = "rlib"`, `feature(asm_goto_with_outputs)`. The file carries 25 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`, `CHECK-NEXT`; notable checked labels/symbols `asm_goto`, `callbr`, `to`, `asm_goto_with_outputs`, `ret`, `asm_goto_with_outputs_use_in_label`, `asm_goto_noreturn`, `asm_goto_noreturn_with_outputs`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `asm_goto`, `asm_goto_with_outputs`, `asm_goto_with_outputs_use_in_label`, `asm_goto_noreturn`, `asm_goto_noreturn_with_outputs`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are imports/includes `std::arch::asm`; Rust inline/global assembly support.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `asm_goto`, `asm_goto_with_outputs`, `asm_goto_with_outputs_use_in_label`, `asm_goto_noreturn`, `asm_goto_noreturn_with_outputs` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; target-specific assumptions must stay aligned with the declared compiletest revisions; unsafe, FFI, or assembly snippets may encode ABI details that are easy to weaken accidentally.

## Test/Build Signals

Compiletest directives include: `compile-flags: -Copt-level=3`; `only-x86_64`. The file carries 25 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`, `CHECK-NEXT`; notable checked labels/symbols `asm_goto`, `callbr`, `to`, `asm_goto_with_outputs`, `ret`, `asm_goto_with_outputs_use_in_label`, `asm_goto_noreturn`, `asm_goto_noreturn_with_outputs`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
