# Research: sources/rust/tests/ui/asm/aarch64/type-check-3.rs

## Purpose
This UI test fixture exercises inline/global assembly parsing, validation, target gating, and codegen-facing diagnostics in `type-check-3.rs`. Its local comment context identifies the scenario as: "Types must be listed in the register class.".

## Important APIs/Data Structures
Declared items include `main`, `Simd256bit`. Assembly-facing structures include templates, operands, labels, register classes, options, `sym`/`const` operands, or companion assembler directives.

## Control Flow
Execution or checking enters `main`, where unsafe blocks exercise low-level operations that the test is meant to constrain; assembly macros either execute or force validation diagnostics.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `only-aarch64`
- `compile-flags: -C target-feature=+neon`
- `#![feature(repr_simd)]`
- `use std::arch::aarch64::float64x2_t`
- `use std::arch::{asm, global_asm}`
- `asm!`

## Integration Points
It integrates with compiletest through explicit `//@ compile-flags` settings that select compiler modes.

## Risks
unsafe or assembly-sensitive behavior may vary by target, backend, optimization level, or register validation changes; diagnostic text or span drift can break expected stderr without a semantic compiler regression.

## Test/Build Signals
Compiletest directives: only-aarch64; compile-flags: -C target-feature=+neon. Inline diagnostic markers: ERROR=6, WARN=10. The expected build signal is matching compiler diagnostics.
