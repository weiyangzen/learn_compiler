# Research: sources/rust/tests/ui/asm/aarch64/type-check-2.rs

## Purpose
This UI test fixture exercises inline/global assembly parsing, validation, target gating, and codegen-facing diagnostics in `type-check-2.rs`. Its local comment context identifies the scenario as: "Inputs must be initialized".

## Important APIs/Data Structures
Declared items include `main`, `SimdType`, `SimdNonCopy`, `u8`. Assembly-facing structures include templates, operands, labels, register classes, options, `sym`/`const` operands, or companion assembler directives. Array/slice/vector constructs are central: fixed arrays, slices, `Vec`, indexing, repeat syntax, raw slice pointers, or slice patterns depending on the fixture.

## Control Flow
Execution or checking enters `main`, where unsafe blocks exercise low-level operations that the test is meant to constrain; assembly macros either execute or force validation diagnostics.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `only-aarch64`
- `#![feature(repr_simd, never_type)]`
- `use std::arch::{asm, global_asm}`
- `asm!`

## Integration Points
It integrates with the Rust UI `asm` suite through compiletest directives and `//~` annotations.

## Risks
unsafe or assembly-sensitive behavior may vary by target, backend, optimization level, or register validation changes; diagnostic text or span drift can break expected stderr without a semantic compiler regression.

## Test/Build Signals
Compiletest directives: only-aarch64. Inline diagnostic markers: ERROR=7. The expected build signal is matching compiler diagnostics.
