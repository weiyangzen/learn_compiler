# Research: sources/rust/tests/ui/asm/invalid-sym-operand.rs

## Purpose
This UI test fixture exercises inline/global assembly parsing, validation, target gating, and codegen-facing diagnostics in `invalid-sym-operand.rs`. Its local comment context identifies the scenario as: "Sym operands must point to a function or static".

## Important APIs/Data Structures
Declared items include `main`, `generic`, `const`, `S`, `let`, `C`. Assembly-facing structures include templates, operands, labels, register classes, options, `sym`/`const` operands, or companion assembler directives.

## Control Flow
Execution or checking enters `main`, where unsafe blocks exercise low-level operations that the test is meant to constrain; assembly macros either execute or force validation diagnostics.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `needs-asm-support`
- `ignore-nvptx64`
- `ignore-spirv`
- `use std::arch::{asm, global_asm}`
- `asm!`
- `global_asm!`

## Integration Points
It integrates with the Rust UI `asm` suite through compiletest directives and `//~` annotations.

## Risks
unsafe or assembly-sensitive behavior may vary by target, backend, optimization level, or register validation changes; diagnostic text or span drift can break expected stderr without a semantic compiler regression.

## Test/Build Signals
Compiletest directives: needs-asm-support; ignore-nvptx64; ignore-spirv. Inline diagnostic markers: ERROR=3. The expected build signal is matching compiler diagnostics.
