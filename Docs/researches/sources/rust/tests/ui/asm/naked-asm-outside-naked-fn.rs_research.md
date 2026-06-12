# Research: sources/rust/tests/ui/asm/naked-asm-outside-naked-fn.rs

## Purpose
This UI test fixture exercises inline/global assembly parsing, validation, target gating, and codegen-facing diagnostics in `naked-asm-outside-naked-fn.rs`. It is a negative diagnostic fixture with expected compiler errors annotated inline.

## Important APIs/Data Structures
Declared items include `main`, `test1`, `test2`, `test3`, `test4`. Assembly-facing structures include templates, operands, labels, register classes, options, `sym`/`const` operands, or companion assembler directives.

## Control Flow
Execution or checking enters `main`, where unsafe blocks exercise low-level operations that the test is meant to constrain; assembly macros either execute or force validation diagnostics.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `edition: 2021`
- `needs-asm-support`
- `ignore-nvptx64`
- `ignore-spirv`
- `#![crate_type = "lib"]`
- `use std::arch::naked_asm`
- `asm!`

## Integration Points
It integrates with the Rust UI `asm` suite through compiletest directives and `//~` annotations.

## Risks
unsafe or assembly-sensitive behavior may vary by target, backend, optimization level, or register validation changes; diagnostic text or span drift can break expected stderr without a semantic compiler regression; edition-gated parser and lint behavior must stay aligned with compatibility policy.

## Test/Build Signals
Compiletest directives: edition: 2021; needs-asm-support; ignore-nvptx64; ignore-spirv. Inline diagnostic markers: ERROR=3. The expected build signal is matching compiler diagnostics.
