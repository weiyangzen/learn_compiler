# Research: sources/rust/tests/ui/asm/naked-functions-rustic-abi.rs

## Purpose
This UI test fixture exercises inline/global assembly parsing, validation, target gating, and codegen-facing diagnostics in `naked-functions-rustic-abi.rs`. It is a positive fixture that should compile, check, or run under the stated directives.

## Important APIs/Data Structures
Declared items include `rust_implicit`, `rust_explicit`, `rust_cold`. Assembly-facing structures include templates, operands, labels, register classes, options, `sym`/`const` operands, or companion assembler directives.

## Control Flow
The fixture defines helper functions (`rust_implicit`, `rust_explicit`, `rust_cold`) that are reached through direct calls, auxiliary-crate use, or compile-time checking.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `revisions: x86_64 aarch64`
- `[aarch64] only-aarch64`
- `[x86_64] only-x86_64`
- `needs-asm-support`
- `#![feature(naked_functions_rustic_abi, rust_cold_cc)]`
- `#![crate_type = "lib"]`
- `use std::arch::{asm, naked_asm}`
- `asm!`

## Integration Points
Revision directives make one source participate in multiple expected-output scenarios.

## Risks
unsafe or assembly-sensitive behavior may vary by target, backend, optimization level, or register validation changes.

## Test/Build Signals
Compiletest directives: revisions: x86_64 aarch64; [aarch64] only-aarch64; [x86_64] only-x86_64; build-pass; needs-asm-support. No inline diagnostic markers were detected; success is determined by directive mode and runtime assertions if present. The expected build signal is successful checking/building without unexpected diagnostics.
