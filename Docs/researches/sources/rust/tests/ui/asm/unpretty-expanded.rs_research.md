# Research: sources/rust/tests/ui/asm/unpretty-expanded.rs

## Purpose
This UI test fixture exercises inline/global assembly parsing, validation, target gating, and codegen-facing diagnostics in `unpretty-expanded.rs`. It is a positive fixture that should compile, check, or run under the stated directives.

## Important APIs/Data Structures
The file has little or no named Rust API surface; its important structure is the source expression, directive set, or assembler text itself. Assembly-facing structures include templates, operands, labels, register classes, options, `sym`/`const` operands, or companion assembler directives.

## Control Flow
There is no substantive runtime path; compiletest parses the file and checks directives plus inline diagnostic expectations.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `needs-asm-support`
- `compile-flags: -Zunpretty=expanded`
- `edition: 2015`
- `asm!`
- `global_asm!`

## Integration Points
It integrates with compiletest through explicit `//@ compile-flags` settings that select compiler modes.

## Risks
unsafe or assembly-sensitive behavior may vary by target, backend, optimization level, or register validation changes; edition-gated parser and lint behavior must stay aligned with compatibility policy.

## Test/Build Signals
Compiletest directives: needs-asm-support; check-pass; compile-flags: -Zunpretty=expanded; edition: 2015. No inline diagnostic markers were detected; success is determined by directive mode and runtime assertions if present. The expected build signal is successful checking/building without unexpected diagnostics.
