# Research: sources/rust/tests/codegen-llvm/cast-optimized.rs

## Purpose

`sources/rust/tests/codegen-llvm/cast-optimized.rs` is a LLVM IR codegen compiletest fixture. This tests that LLVM can optimize based on the niches in the source or destination types for casts. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `u32_index`, `char_as_u32_index`. Crate attributes/features: `crate_type = "lib"`. The file carries 4 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`, `CHECK-NOT`; notable checked labels/symbols `u32_index`, `call`, `char_as_u32_index`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `u32_index`, `char_as_u32_index`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are Rust compiler test harness, rustc codegen, and LLVM/FileCheck output matching.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `u32_index`, `char_as_u32_index` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; negative checks can miss regressions if nearby positive anchors are renamed or removed.

## Test/Build Signals

Compiletest directives include: `compile-flags: -Copt-level=3 -Z merge-functions=disabled`. The file carries 4 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`, `CHECK-NOT`; notable checked labels/symbols `u32_index`, `call`, `char_as_u32_index`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
