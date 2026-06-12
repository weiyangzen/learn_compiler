# Research: sources/rust/tests/ui/asm/naked-invalid-attr.rs

## Purpose
This UI test fixture exercises inline/global assembly parsing, validation, target gating, and codegen-facing diagnostics in `naked-invalid-attr.rs`. Its local comment context identifies the scenario as: "Checks that the #[unsafe(naked)] attribute can be placed on function definitions only.".

## Important APIs/Data Structures
Declared items include `f`, `invoke`, `ok`, `g`, `h`, `main`, `issue_140082`, `S`, `Invoke`. Important impl targets include `Invoke for S`, `S`. Assembly-facing structures include templates, operands, labels, register classes, options, `sym`/`const` operands, or companion assembler directives.

## Control Flow
Execution or checking enters `main`, where unsafe blocks exercise low-level operations that the test is meant to constrain; assembly macros either execute or force validation diagnostics.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `edition:2015`
- `needs-asm-support`
- `use std::arch::naked_asm`
- `asm!`

## Integration Points
It integrates with the Rust UI `asm` suite through compiletest directives and `//~` annotations.

## Risks
unsafe or assembly-sensitive behavior may vary by target, backend, optimization level, or register validation changes; diagnostic text or span drift can break expected stderr without a semantic compiler regression; edition-gated parser and lint behavior must stay aligned with compatibility policy.

## Test/Build Signals
Compiletest directives: edition:2015; needs-asm-support. Inline diagnostic markers: ERROR=8. The expected build signal is matching compiler diagnostics.
