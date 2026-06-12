# Research: sources/rust/tests/ui/asm/naked-asm-mono-sym-fn.rs

## Purpose
This UI test fixture exercises inline/global assembly parsing, validation, target gating, and codegen-facing diagnostics in `naked-asm-mono-sym-fn.rs`. Its local comment context identifies the scenario as: "Regression test for <https://github.com/rust-lang/rust/issues/140373>.".

## Important APIs/Data Structures
Declared items include `t`, `foo`, `main`, `E`, `Tr`, `C`. Assembly-facing structures include templates, operands, labels, register classes, options, `sym`/`const` operands, or companion assembler directives.

## Control Flow
Execution or checking enters `main`, where unsafe blocks exercise low-level operations that the test is meant to constrain; assembly macros either execute or force validation diagnostics.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `edition: 2021`
- `needs-asm-support`
- `only-x86_64`
- `asm!`

## Integration Points
It integrates with the Rust UI `asm` suite through compiletest directives and `//~` annotations.

## Risks
unsafe or assembly-sensitive behavior may vary by target, backend, optimization level, or register validation changes; edition-gated parser and lint behavior must stay aligned with compatibility policy.

## Test/Build Signals
Compiletest directives: edition: 2021; needs-asm-support; only-x86_64; build-pass. No inline diagnostic markers were detected; success is determined by directive mode and runtime assertions if present. The expected build signal is successful checking/building without unexpected diagnostics.
