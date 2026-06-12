# Research: sources/rust/tests/ui/asm/naked-functions-instruction-set.rs

## Purpose
This UI test fixture exercises inline/global assembly parsing, validation, target gating, and codegen-facing diagnostics in `naked-functions-instruction-set.rs`. It is a positive fixture that should compile, check, or run under the stated directives.

## Important APIs/Data Structures
Declared items include `test_thumb`, `test_arm`. Assembly-facing structures include templates, operands, labels, register classes, options, `sym`/`const` operands, or companion assembler directives.

## Control Flow
The fixture defines helper functions (`test_thumb`, `test_arm`) that are reached through direct calls, auxiliary-crate use, or compile-time checking.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `compile-flags: --target armv5te-unknown-linux-gnueabi`
- `needs-llvm-components: arm`
- `ignore-backends: gcc`
- `#![crate_type = "lib"]`
- `#![feature(no_core)]`
- `#![no_core]`
- `extern crate minicore`
- `use minicore::*`
- `asm!`

## Integration Points
It integrates with compiletest through explicit `//@ compile-flags` settings that select compiler modes.

## Risks
unsafe or assembly-sensitive behavior may vary by target, backend, optimization level, or register validation changes.

## Test/Build Signals
Compiletest directives: compile-flags: --target armv5te-unknown-linux-gnueabi; needs-llvm-components: arm; build-pass; ignore-backends: gcc. No inline diagnostic markers were detected; success is determined by directive mode and runtime assertions if present. The expected build signal is successful checking/building without unexpected diagnostics.
