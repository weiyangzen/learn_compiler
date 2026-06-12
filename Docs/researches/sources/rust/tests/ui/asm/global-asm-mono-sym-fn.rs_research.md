# Research: sources/rust/tests/ui/asm/global-asm-mono-sym-fn.rs

## Purpose
This UI test fixture exercises inline/global assembly parsing, validation, target gating, and codegen-facing diagnostics in `global-asm-mono-sym-fn.rs`. Its local comment context identifies the scenario as: "Test that we're properly monomorphizing sym args in global asm blocks".

## Important APIs/Data Structures
Declared items include `foo`, `bar`, `Foo`. Important impl targets include `Foo for i32`. Assembly-facing structures include templates, operands, labels, register classes, options, `sym`/`const` operands, or companion assembler directives.

## Control Flow
The fixture defines helper functions (`foo`, `bar`, `bar`) that are reached through direct calls, auxiliary-crate use, or compile-time checking.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `edition: 2021`
- `needs-asm-support`
- `only-x86_64-unknown-linux-gnu`
- `use std::arch::global_asm`
- `asm!`
- `global_asm!`

## Integration Points
It integrates with the Rust UI `asm` suite through compiletest directives and `//~` annotations.

## Risks
unsafe or assembly-sensitive behavior may vary by target, backend, optimization level, or register validation changes; edition-gated parser and lint behavior must stay aligned with compatibility policy.

## Test/Build Signals
Compiletest directives: edition: 2021; needs-asm-support; only-x86_64-unknown-linux-gnu; build-pass. No inline diagnostic markers were detected; success is determined by directive mode and runtime assertions if present. The expected build signal is successful checking/building without unexpected diagnostics.
