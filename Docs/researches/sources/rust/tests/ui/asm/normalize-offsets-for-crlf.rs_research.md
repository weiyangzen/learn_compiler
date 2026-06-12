# Research: sources/rust/tests/ui/asm/normalize-offsets-for-crlf.rs

## Purpose
This UI test fixture exercises inline/global assembly parsing, validation, target gating, and codegen-facing diagnostics in `normalize-offsets-for-crlf.rs`. Its local comment context identifies the scenario as: "Byte positions into inline assembly reported by codegen errors require normalization or else".

## Important APIs/Data Structures
Declared items include `main`. Assembly-facing structures include templates, operands, labels, register classes, options, `sym`/`const` operands, or companion assembler directives.

## Control Flow
Execution or checking enters `main`, where assembly macros either execute or force validation diagnostics.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `only-x86_64`
- `needs-backends: llvm`
- `asm!`
- `global_asm!`

## Integration Points
It integrates with the Rust UI `asm` suite through compiletest directives and `//~` annotations.

## Risks
unsafe or assembly-sensitive behavior may vary by target, backend, optimization level, or register validation changes; diagnostic text or span drift can break expected stderr without a semantic compiler regression.

## Test/Build Signals
Compiletest directives: only-x86_64; needs-backends: llvm. Inline diagnostic markers: ERROR=1. The expected build signal is matching compiler diagnostics.
