# Research: sources/rust/tests/ui/asm/naked-functions-testattrs.rs

## Purpose
This UI test fixture exercises inline/global assembly parsing, validation, target gating, and codegen-facing diagnostics in `naked-functions-testattrs.rs`. It is a negative diagnostic fixture with expected compiler errors annotated inline.

## Important APIs/Data Structures
Declared items include `test_naked`, `test_naked_should_panic`, `test_naked_ignore`, `bench_naked`. Assembly-facing structures include templates, operands, labels, register classes, options, `sym`/`const` operands, or companion assembler directives.

## Control Flow
The fixture defines helper functions (`test_naked`, `test_naked_should_panic`, `test_naked_ignore`, `bench_naked`) that are reached through direct calls, auxiliary-crate use, or compile-time checking.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `needs-asm-support`
- `compile-flags: --test`
- `#![feature(test)]`
- `#![crate_type = "lib"]`
- `use std::arch::naked_asm`
- `asm!`

## Integration Points
It integrates with compiletest through explicit `//@ compile-flags` settings that select compiler modes.

## Risks
unsafe or assembly-sensitive behavior may vary by target, backend, optimization level, or register validation changes; diagnostic text or span drift can break expected stderr without a semantic compiler regression.

## Test/Build Signals
Compiletest directives: needs-asm-support; compile-flags: --test. Inline diagnostic markers: ERROR=4. The expected build signal is matching compiler diagnostics.
