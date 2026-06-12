# Research: sources/rust/tests/ui/asm/x86_64/goto.rs

## Purpose
This UI test fixture exercises inline/global assembly parsing, validation, target gating, and codegen-facing diagnostics in `goto.rs`. Its local comment context identifies the scenario as: "asm goto with outputs cause miscompilation in LLVM when multiple outputs are present.".

## Important APIs/Data Structures
Declared items include `goto_fallthough`, `goto_jump`, `goto_out_fallthrough`, `goto_out_jump`, `goto_out_jump_noreturn`, `goto_multi_out`, `goto_noreturn`, `goto_noreturn_diverge`, `main`. Assembly-facing structures include templates, operands, labels, register classes, options, `sym`/`const` operands, or companion assembler directives.

## Control Flow
Execution or checking enters `main`, where runtime assertions validate values, panics, or side effects; unsafe blocks exercise low-level operations that the test is meant to constrain; assembly macros either execute or force validation diagnostics.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `only-x86_64`
- `needs-asm-support`
- `ignore-backends: gcc`
- `#![deny(unreachable_code)]`
- `#![feature(asm_goto_with_outputs)]`
- `use std::arch::asm`
- `core::arch::asm`
- `asm!`

## Integration Points
It integrates with the Rust UI `asm` suite through compiletest directives and `//~` annotations.

## Risks
unsafe or assembly-sensitive behavior may vary by target, backend, optimization level, or register validation changes; diagnostic text or span drift can break expected stderr without a semantic compiler regression.

## Test/Build Signals
Compiletest directives: only-x86_64; run-pass; needs-asm-support; ignore-backends: gcc. Inline diagnostic markers: WARN=2. Runtime assertions provide an additional pass/fail signal. The expected build signal is compile plus successful execution.
