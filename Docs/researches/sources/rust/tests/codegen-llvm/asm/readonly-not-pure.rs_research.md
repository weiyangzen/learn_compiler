# Research: sources/rust/tests/codegen-llvm/asm/readonly-not-pure.rs

## Purpose

`sources/rust/tests/codegen-llvm/asm/readonly-not-pure.rs` is a LLVM IR codegen compiletest fixture. Test that when an inline assembly block specifies `readonly` but not `pure`, a detailed `MemoryEffects` is provided to LLVM: this assembly block is not allowed to perform writes, but it may have side-effects. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `no_options`, `readonly_pure`, `readonly_not_pure`. Constants/statics: `VAR`. Imports/includes: `minicore::*`, `minicore`. Crate attributes/features: `crate_type = "rlib"`, `feature(no_core)`, `no_core`. The file carries 7 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`, `CHECK-NOT`; notable checked labels/symbols `no_options`, `call`, `readonly_pure`, `readonly_not_pure`, `attributes`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `no_options`, `readonly_pure`, `readonly_not_pure`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are imports/includes `minicore::*`, `minicore`; the compiletest-provided `minicore` crate; Rust inline/global assembly support; LLVM target components `x86`; targets `x86_64-unknown-linux-gnu`.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `no_options`, `readonly_pure`, `readonly_not_pure` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; target-specific assumptions must stay aligned with the declared compiletest revisions; unsafe, FFI, or assembly snippets may encode ABI details that are easy to weaken accidentally; negative checks can miss regressions if nearby positive anchors are renamed or removed.

## Test/Build Signals

Compiletest directives include: `add-minicore`; `compile-flags: -Copt-level=3 --target x86_64-unknown-linux-gnu`; `needs-llvm-components: x86`. The file carries 7 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`, `CHECK-NOT`; notable checked labels/symbols `no_options`, `call`, `readonly_pure`, `readonly_not_pure`, `attributes`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
