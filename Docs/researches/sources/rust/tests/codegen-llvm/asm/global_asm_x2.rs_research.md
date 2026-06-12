# Research: sources/rust/tests/codegen-llvm/asm/global_asm_x2.rs

## Purpose

`sources/rust/tests/codegen-llvm/asm/global_asm_x2.rs` is a LLVM IR codegen compiletest fixture. any other global_asm will be appended to this first block, so: no checks here; this has been appended to the first occurrence It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `foo`, `baz`, `bar`, `quux`. Imports/includes: `core::arch::global_asm`. Crate attributes/features: `crate_type = "lib"`, `no_std`. The file carries 6 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`; notable checked labels/symbols `foo`, `module`, `bar`, `baz`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `foo`, `baz`, `bar`, `quux`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are imports/includes `core::arch::global_asm`; Rust inline/global assembly support.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `foo`, `baz`, `bar`, `quux` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; target-specific assumptions must stay aligned with the declared compiletest revisions; unsafe, FFI, or assembly snippets may encode ABI details that are easy to weaken accidentally.

## Test/Build Signals

Compiletest directives include: `revisions: x32 x64`; `[x32] only-x86`; `[x64] only-x86_64`; `compile-flags: -C no-prepopulate-passes`. The file carries 6 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`; notable checked labels/symbols `foo`, `module`, `bar`, `baz`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
