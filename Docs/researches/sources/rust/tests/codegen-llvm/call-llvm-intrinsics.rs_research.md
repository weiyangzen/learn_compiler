# Research: sources/rust/tests/codegen-llvm/call-llvm-intrinsics.rs

## Purpose

`sources/rust/tests/codegen-llvm/call-llvm-intrinsics.rs` is a LLVM IR codegen compiletest fixture. Ensure that we `call` LLVM intrinsics instead of trying to `invoke` them It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `drop`, `sqrt`, `do_call`. Types/data structures: `struct A`. Crate attributes/features: `feature(link_llvm_intrinsics)`, `crate_type = "lib"`. The file carries 1 FileCheck-style expectation lines; prefixes `CHECK`; notable checked labels/symbols `call`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `drop`, `sqrt`, `do_call`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are Rust compiler test harness, rustc codegen, and LLVM/FileCheck output matching.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `drop`, `sqrt`, `do_call` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; unsafe, FFI, or assembly snippets may encode ABI details that are easy to weaken accidentally.

## Test/Build Signals

Compiletest directives include: `compile-flags: -C no-prepopulate-passes -Copt-level=0`; `ignore-riscv64`; `ignore-loongarch64`. The file carries 1 FileCheck-style expectation lines; prefixes `CHECK`; notable checked labels/symbols `call`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
