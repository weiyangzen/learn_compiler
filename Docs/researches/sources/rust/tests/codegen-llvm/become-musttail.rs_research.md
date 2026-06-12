# Research: sources/rust/tests/codegen-llvm/become-musttail.rs

## Purpose

`sources/rust/tests/codegen-llvm/become-musttail.rs` is a LLVM IR codegen compiletest fixture. This fixture exercises Rust compiler code generation for become musttail and checks the emitted output against stable patterns. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `fibonacci`. Crate attributes/features: `crate_type = "lib"`, `feature(explicit_tail_calls)`. The file carries 3 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`, `CHECK-NEXT`; notable checked labels/symbols `fibonacci`, `musttail`, `ret`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `fibonacci`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are Rust compiler test harness, rustc codegen, and LLVM/FileCheck output matching.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `fibonacci` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change.

## Test/Build Signals

Compiletest directives include: `compile-flags: -C opt-level=0 -Cpanic=abort -C no-prepopulate-passes`; `needs-unwind`. The file carries 3 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`, `CHECK-NEXT`; notable checked labels/symbols `fibonacci`, `musttail`, `ret`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
