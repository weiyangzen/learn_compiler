# Research: sources/rust/tests/codegen-llvm/asm/critical.rs

## Purpose

`sources/rust/tests/codegen-llvm/asm/critical.rs` is a LLVM IR codegen compiletest fixture. Regression test for #137867. Check that critical edges have been split before code generation, and so all stores to the asm output occur on disjoint paths without any of them jumping to another callbr label. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `f`. Imports/includes: `std::arch::asm`. Crate attributes/features: `feature(asm_goto_with_outputs)`, `crate_type = "lib"`. The file carries 15 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`, `CHECK-NEXT`; notable checked labels/symbols `f`, `to`, `store`, `br`, `ret`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `f`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are imports/includes `std::arch::asm`; Rust inline/global assembly support.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `f` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; target-specific assumptions must stay aligned with the declared compiletest revisions; unsafe, FFI, or assembly snippets may encode ABI details that are easy to weaken accidentally.

## Test/Build Signals

Compiletest directives include: `only-x86_64`; `compile-flags: -C no-prepopulate-passes`. The file carries 15 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`, `CHECK-NEXT`; notable checked labels/symbols `f`, `to`, `store`, `br`, `ret`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
