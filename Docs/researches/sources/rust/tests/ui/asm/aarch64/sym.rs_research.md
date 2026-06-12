# Research: sources/rust/tests/ui/asm/aarch64/sym.rs

## Purpose
This UI test fixture exercises inline/global assembly parsing, validation, target gating, and codegen-facing diagnostics in `sym.rs`. Its local comment context identifies the scenario as: "The compiler will generate a shim to hide the caller location parameter.".

## Important APIs/Data Structures
Declared items include `f1`, `f2`, `main`, `u32`, `S1`, `S2`, `call`, `static_addr`, `static_tls_addr`. Assembly-facing structures include templates, operands, labels, register classes, options, `sym`/`const` operands, or companion assembler directives.

## Control Flow
Execution or checking enters `main`, where runtime assertions validate values, panics, or side effects; unsafe blocks exercise low-level operations that the test is meant to constrain; assembly macros either execute or force validation diagnostics.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `only-aarch64`
- `only-linux`
- `needs-asm-support`
- `#![feature(thread_local)]`
- `use std::arch::asm`
- `asm!`

## Integration Points
It integrates with the Rust UI `asm` suite through compiletest directives and `//~` annotations.

## Risks
unsafe or assembly-sensitive behavior may vary by target, backend, optimization level, or register validation changes.

## Test/Build Signals
Compiletest directives: only-aarch64; only-linux; needs-asm-support; run-pass. No inline diagnostic markers were detected; success is determined by directive mode and runtime assertions if present. Runtime assertions provide an additional pass/fail signal. The expected build signal is compile plus successful execution.
