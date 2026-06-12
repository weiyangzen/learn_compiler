# Research: sources/rust/tests/ui/asm/binary_asm_labels.rs

## Purpose
This UI test fixture exercises inline/global assembly parsing, validation, target gating, and codegen-facing diagnostics in `binary_asm_labels.rs`. Its local comment context identifies the scenario as: "tests that labels containing only the digits 0 and 1 are rejected".

## Important APIs/Data Structures
Declared items include `main`. Assembly-facing structures include templates, operands, labels, register classes, options, `sym`/`const` operands, or companion assembler directives.

## Control Flow
Execution or checking enters `main`, where unsafe blocks exercise low-level operations that the test is meant to constrain; assembly macros either execute or force validation diagnostics.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `needs-asm-support`
- `only-x86_64`
- `use std::arch::{asm, global_asm}`
- `asm!`

## Integration Points
It integrates with the Rust UI `asm` suite through compiletest directives and `//~` annotations.

## Risks
unsafe or assembly-sensitive behavior may vary by target, backend, optimization level, or register validation changes; diagnostic text or span drift can break expected stderr without a semantic compiler regression.

## Test/Build Signals
Compiletest directives: needs-asm-support; only-x86_64. Inline diagnostic markers: ERROR=5. The expected build signal is matching compiler diagnostics.
