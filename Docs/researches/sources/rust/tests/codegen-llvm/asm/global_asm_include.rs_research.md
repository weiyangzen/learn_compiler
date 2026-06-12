# Research: sources/rust/tests/codegen-llvm/asm/global_asm_include.rs

## Purpose

`sources/rust/tests/codegen-llvm/asm/global_asm_include.rs` is a LLVM IR codegen compiletest fixture. This fixture exercises inline or global assembly lowering for global asm include and checks the emitted LLVM IR constraints or assembly integration. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `foo`, `baz`. Imports/includes: `std::arch::global_asm`. Crate attributes/features: `crate_type = "lib"`. The file carries 4 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`; notable checked labels/symbols `foo`, `module`, `baz`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `foo`, `baz`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are imports/includes `std::arch::global_asm`; Rust inline/global assembly support.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `foo`, `baz` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; target-specific assumptions must stay aligned with the declared compiletest revisions; unsafe, FFI, or assembly snippets may encode ABI details that are easy to weaken accidentally.

## Test/Build Signals

Compiletest directives include: `revisions: x32 x64`; `[x32] only-x86`; `[x64] only-x86_64`; `compile-flags: -C no-prepopulate-passes`. The file carries 4 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`; notable checked labels/symbols `foo`, `module`, `baz`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
