# Research: sources/rust/tests/codegen-llvm/array-equality.rs

## Purpose

`sources/rust/tests/codegen-llvm/array-equality.rs` is a LLVM IR codegen compiletest fixture. New LLVM expands the bcmp earlier, so this becomes wide reads + icmp No allocas or calls, and at least one icmp It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `array_eq_value`, `array_eq_ref`, `array_eq_value_still_passed_by_pointer`, `array_eq_long`, `array_char_eq`, `array_eq_zero_short`, `array_eq_none_short`, `array_eq_zero_nested`, `array_eq_zero_mid`, `array_eq_zero_long`. Crate attributes/features: `crate_type = "lib"`. The file carries 49 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK-NEXT`, `CHECK`, `CHECK-NOT`, `CHECK-SAME`; notable checked labels/symbols `array_eq_value`, `start`, `ret`, `array_eq_ref`, `load`, `icmp`, `array_eq_value_still_passed_by_pointer`, `alloca`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `array_eq_value`, `array_eq_ref`, `array_eq_value_still_passed_by_pointer`, `array_eq_long`, `array_char_eq`, `array_eq_zero_short`, `array_eq_none_short`, `array_eq_zero_nested`, `array_eq_zero_mid`, `array_eq_zero_long`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are Rust compiler test harness, rustc codegen, and LLVM/FileCheck output matching.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `array_eq_value`, `array_eq_ref`, `array_eq_value_still_passed_by_pointer`, `array_eq_long`, `array_char_eq`, `array_eq_zero_short` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; target-specific assumptions must stay aligned with the declared compiletest revisions; negative checks can miss regressions if nearby positive anchors are renamed or removed.

## Test/Build Signals

Compiletest directives include: `revisions: llvm-current llvm-next`; `[llvm-current] ignore-llvm-version: 23-99`; `[llvm-next] min-llvm-version: 23`; `compile-flags: -Copt-level=3 -Z merge-functions=disabled`; `only-x86_64`. The file carries 49 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK-NEXT`, `CHECK`, `CHECK-NOT`, `CHECK-SAME`; notable checked labels/symbols `array_eq_value`, `start`, `ret`, `array_eq_ref`, `load`, `icmp`, `array_eq_value_still_passed_by_pointer`, `alloca`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
