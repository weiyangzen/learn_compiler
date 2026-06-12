# Research: sources/rust/tests/codegen-llvm/autovec/dont-shuffle-bswaps-opt3.rs

## Purpose

`sources/rust/tests/codegen-llvm/autovec/dont-shuffle-bswaps-opt3.rs` is a LLVM IR codegen compiletest fixture. This test is paired with the arch-neutral -opt2.rs test The code is from https://github.com/rust-lang/rust/issues/122805. Ensure we do not generate the shufflevector instruction to avoid complicating the code. On higher opt levels, this should just be a bswap: It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `convert`. Crate attributes/features: `crate_type = "lib"`, `no_std`. The file carries 6 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK-NOT`, `CHECK`, `CHECK-NEXT`; notable checked labels/symbols `define`, `shufflevector`, `load`, `call`, `store`, `ret`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `convert`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are Rust compiler test harness, rustc codegen, and LLVM/FileCheck output matching.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `convert` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; target-specific assumptions must stay aligned with the declared compiletest revisions; unsafe, FFI, or assembly snippets may encode ABI details that are easy to weaken accidentally; negative checks can miss regressions if nearby positive anchors are renamed or removed.

## Test/Build Signals

Compiletest directives include: `revisions: AARCH64 X86_64 Z13`; `compile-flags: -Copt-level=3`; `[AARCH64] only-aarch64`; `[X86_64] only-x86_64`; `[Z13] only-s390x`; `[Z13] compile-flags: -Ctarget-cpu=z13`. The file carries 6 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK-NOT`, `CHECK`, `CHECK-NEXT`; notable checked labels/symbols `define`, `shufflevector`, `load`, `call`, `store`, `ret`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
