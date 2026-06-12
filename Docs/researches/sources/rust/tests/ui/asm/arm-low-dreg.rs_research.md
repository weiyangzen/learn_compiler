# Research: sources/rust/tests/ui/asm/arm-low-dreg.rs

## Purpose
This UI test fixture exercises inline/global assembly parsing, validation, target gating, and codegen-facing diagnostics in `arm-low-dreg.rs`. Its local comment context identifies the scenario as: "We accidentally classified "d0"..="d15" as dregs, even though they are in dreg_low16,".

## Important APIs/Data Structures
Declared items include `f`. Assembly-facing structures include templates, operands, labels, register classes, options, `sym`/`const` operands, or companion assembler directives.

## Control Flow
The fixture defines helper functions (`f`) that are reached through direct calls, auxiliary-crate use, or compile-time checking.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `compile-flags: --target=armv7-unknown-linux-gnueabihf`
- `needs-llvm-components: arm`
- `ignore-backends: gcc`
- `#![feature(no_core)]`
- `#![crate_type = "rlib"]`
- `#![no_core]`
- `extern crate minicore`
- `use minicore::*`
- `asm!`

## Integration Points
It integrates with compiletest through explicit `//@ compile-flags` settings that select compiler modes.

## Risks
unsafe or assembly-sensitive behavior may vary by target, backend, optimization level, or register validation changes.

## Test/Build Signals
Compiletest directives: build-pass; compile-flags: --target=armv7-unknown-linux-gnueabihf; needs-llvm-components: arm; ignore-backends: gcc. No inline diagnostic markers were detected; success is determined by directive mode and runtime assertions if present. The expected build signal is successful checking/building without unexpected diagnostics.
