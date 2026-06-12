# Research: sources/rust/tests/codegen-llvm/array-codegen.rs

## Purpose

`sources/rust/tests/codegen-llvm/array-codegen.rs` is a LLVM IR codegen compiletest fixture. store i32 %0, ptr %[[TEMP]] It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `array_load`, `array_store`, `array_copy`, `array_copy_1_element`, `array_copy_2_elements`. Crate attributes/features: `crate_type = "lib"`. The file carries 33 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK-NOT`, `CHECK`; notable checked labels/symbols `array_load`, `alloca`, `call`, `ret`, `array_store`, `array_copy`, `array_copy_1_element`, `array_copy_2_elements`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `array_load`, `array_store`, `array_copy`, `array_copy_1_element`, `array_copy_2_elements`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are Rust compiler test harness, rustc codegen, and LLVM/FileCheck output matching.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `array_load`, `array_store`, `array_copy`, `array_copy_1_element`, `array_copy_2_elements` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; negative checks can miss regressions if nearby positive anchors are renamed or removed.

## Test/Build Signals

Compiletest directives include: `compile-flags: -Copt-level=3 -C no-prepopulate-passes`. The file carries 33 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK-NOT`, `CHECK`; notable checked labels/symbols `array_load`, `alloca`, `call`, `ret`, `array_store`, `array_copy`, `array_copy_1_element`, `array_copy_2_elements`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
