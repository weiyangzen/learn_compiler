# Research: sources/rust/tests/ui/asm/binary_asm_labels_allowed.rs

## Purpose
This UI test fixture exercises inline/global assembly parsing, validation, target gating, and codegen-facing diagnostics in `binary_asm_labels_allowed.rs`. Its local comment context identifies the scenario as: "The `binary_asm_labels` lint should only be raised on `x86`. Make sure it".

## Important APIs/Data Structures
Declared items include `main`. Assembly-facing structures include templates, operands, labels, register classes, options, `sym`/`const` operands, or companion assembler directives.

## Control Flow
Execution or checking enters `main`, where unsafe blocks exercise low-level operations that the test is meant to constrain; assembly macros either execute or force validation diagnostics.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `only-aarch64`
- `use std::arch::asm`
- `asm!`

## Integration Points
It integrates with the Rust UI `asm` suite through compiletest directives and `//~` annotations.

## Risks
unsafe or assembly-sensitive behavior may vary by target, backend, optimization level, or register validation changes.

## Test/Build Signals
Compiletest directives: build-pass; only-aarch64. No inline diagnostic markers were detected; success is determined by directive mode and runtime assertions if present. The expected build signal is successful checking/building without unexpected diagnostics.
