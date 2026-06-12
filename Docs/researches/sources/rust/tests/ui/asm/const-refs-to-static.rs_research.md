# Research: sources/rust/tests/ui/asm/const-refs-to-static.rs

## Purpose
This UI test fixture exercises inline/global assembly parsing, validation, target gating, and codegen-facing diagnostics in `const-refs-to-static.rs`. It is a negative diagnostic fixture with expected compiler errors annotated inline.

## Important APIs/Data Structures
Declared items include `inline`, `main`, `FOO`, `addr_of`. Assembly-facing structures include templates, operands, labels, register classes, options, `sym`/`const` operands, or companion assembler directives.

## Control Flow
Execution or checking enters `main`, where unsafe blocks exercise low-level operations that the test is meant to constrain; assembly macros either execute or force validation diagnostics.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `needs-asm-support`
- `ignore-nvptx64`
- `ignore-spirv`
- `use std::arch::{asm, global_asm}`
- `use std::ptr::addr_of`
- `asm!`
- `global_asm!`

## Integration Points
It integrates with the Rust UI `asm` suite through compiletest directives and `//~` annotations.

## Risks
unsafe or assembly-sensitive behavior may vary by target, backend, optimization level, or register validation changes; diagnostic text or span drift can break expected stderr without a semantic compiler regression.

## Test/Build Signals
Compiletest directives: needs-asm-support; ignore-nvptx64; ignore-spirv. Inline diagnostic markers: ERROR=2. The expected build signal is matching compiler diagnostics.
