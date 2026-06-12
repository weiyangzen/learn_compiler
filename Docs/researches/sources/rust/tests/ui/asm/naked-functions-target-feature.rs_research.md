# Research: sources/rust/tests/ui/asm/naked-functions-target-feature.rs

## Purpose
This UI test fixture exercises inline/global assembly parsing, validation, target gating, and codegen-facing diagnostics in `naked-functions-target-feature.rs`. It is a positive fixture that should compile, check, or run under the stated directives.

## Important APIs/Data Structures
Declared items include `compatible_target_feature`. Assembly-facing structures include templates, operands, labels, register classes, options, `sym`/`const` operands, or companion assembler directives.

## Control Flow
The fixture defines helper functions (`compatible_target_feature`, `compatible_target_feature`) that are reached through direct calls, auxiliary-crate use, or compile-time checking.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `needs-asm-support`
- `#![feature(naked_functions_target_feature)]`
- `#![crate_type = "lib"]`
- `use std::arch::{asm, naked_asm}`
- `asm!`

## Integration Points
It integrates with the Rust UI `asm` suite through compiletest directives and `//~` annotations.

## Risks
unsafe or assembly-sensitive behavior may vary by target, backend, optimization level, or register validation changes.

## Test/Build Signals
Compiletest directives: build-pass; needs-asm-support. No inline diagnostic markers were detected; success is determined by directive mode and runtime assertions if present. The expected build signal is successful checking/building without unexpected diagnostics.
