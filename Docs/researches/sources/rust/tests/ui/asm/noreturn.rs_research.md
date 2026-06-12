# Research: sources/rust/tests/ui/asm/noreturn.rs

## Purpose
This UI test fixture exercises inline/global assembly parsing, validation, target gating, and codegen-facing diagnostics in `noreturn.rs`. It is a positive fixture that should compile, check, or run under the stated directives.

## Important APIs/Data Structures
Declared items include `asm1`, `asm2`, `asm3`. Assembly-facing structures include templates, operands, labels, register classes, options, `sym`/`const` operands, or companion assembler directives.

## Control Flow
The fixture defines helper functions (`asm1`, `asm2`, `asm3`) that are reached through direct calls, auxiliary-crate use, or compile-time checking.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `needs-asm-support`
- `#![feature(never_type)]`
- `#![crate_type = "rlib"]`
- `use std::arch::asm`
- `asm!`

## Integration Points
It integrates with the Rust UI `asm` suite through compiletest directives and `//~` annotations.

## Risks
unsafe or assembly-sensitive behavior may vary by target, backend, optimization level, or register validation changes.

## Test/Build Signals
Compiletest directives: needs-asm-support; check-pass. No inline diagnostic markers were detected; success is determined by directive mode and runtime assertions if present. The expected build signal is successful checking/building without unexpected diagnostics.
