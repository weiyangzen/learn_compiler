# Research: sources/rust/tests/ui/asm/may_unwind_ffi_unwind.rs

## Purpose
This UI test fixture exercises inline/global assembly parsing, validation, target gating, and codegen-facing diagnostics in `may_unwind_ffi_unwind.rs`. Its local comment context identifies the scenario as: "Check that asm!() with options(may_unwind) is considered an FFI call by has_ffi_unwind_calls.".

## Important APIs/Data Structures
Declared items include `asm_may_unwind`, `main`. Assembly-facing structures include templates, operands, labels, register classes, options, `sym`/`const` operands, or companion assembler directives.

## Control Flow
Execution or checking enters `main`, where unsafe blocks exercise low-level operations that the test is meant to constrain; assembly macros either execute or force validation diagnostics.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `needs-asm-support`
- `needs-unwind`
- `#![feature(asm_unwind)]`
- `#![deny(ffi_unwind_calls)]`
- `use std::arch::asm`
- `asm!`

## Integration Points
It integrates with the Rust UI `asm` suite through compiletest directives and `//~` annotations.

## Risks
unsafe or assembly-sensitive behavior may vary by target, backend, optimization level, or register validation changes; diagnostic text or span drift can break expected stderr without a semantic compiler regression.

## Test/Build Signals
Compiletest directives: needs-asm-support; needs-unwind. Inline diagnostic markers: ERROR=1. The expected build signal is matching compiler diagnostics.
