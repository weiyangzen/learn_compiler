# Research: sources/rust/tests/codegen-llvm/bigint-helpers.rs

## Purpose

`sources/rust/tests/codegen-llvm/bigint-helpers.rs` is a LLVM IR codegen compiletest fixture. Note that there's also an assembly test for this, which is what checks for the `ADC` (Add with Carry) instruction on x86 now that the IR we emit uses the preferred instruction phrasing instead of the intrinsic. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `u32_carrying_add`. Crate attributes/features: `crate_type = "lib"`. The file carries 9 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`; notable checked labels/symbols `u32_carrying_add`, `insertvalue`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `u32_carrying_add`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are Rust compiler test harness, rustc codegen, and LLVM/FileCheck output matching.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `u32_carrying_add` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change.

## Test/Build Signals

Compiletest directives include: `compile-flags: -C opt-level=3`. The file carries 9 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`; notable checked labels/symbols `u32_carrying_add`, `insertvalue`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
