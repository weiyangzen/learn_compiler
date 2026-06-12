# Research: sources/rust/tests/ui/asm/inline-asm-with-lifetimes.rs

## Purpose
This UI test fixture exercises inline/global assembly parsing, validation, target gating, and codegen-facing diagnostics in `inline-asm-with-lifetimes.rs`. Its local comment context identifies the scenario as: "lifetime requirement, we should check it!!".

## Important APIs/Data Structures
Declared items include `dep`, `test`, `main`. Assembly-facing structures include templates, operands, labels, register classes, options, `sym`/`const` operands, or companion assembler directives.

## Control Flow
Execution or checking enters `main`, where unsafe blocks exercise low-level operations that the test is meant to constrain; assembly macros either execute or force validation diagnostics.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `revisions: good bad`
- `needs-asm-support`
- `use std::arch::asm`
- `asm!`

## Integration Points
Revision directives make one source participate in multiple expected-output scenarios.

## Risks
unsafe or assembly-sensitive behavior may vary by target, backend, optimization level, or register validation changes; diagnostic text or span drift can break expected stderr without a semantic compiler regression.

## Test/Build Signals
Compiletest directives: revisions: good bad; [good] build-pass; needs-asm-support. Inline diagnostic markers: ERROR=1. The expected build signal is successful checking/building without unexpected diagnostics.
