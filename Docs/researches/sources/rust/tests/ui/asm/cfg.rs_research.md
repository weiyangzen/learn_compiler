# Research: sources/rust/tests/ui/asm/cfg.rs

## Purpose
This UI test fixture exercises inline/global assembly parsing, validation, target gating, and codegen-facing diagnostics in `cfg.rs`. Its local comment context identifies the scenario as: "Check that `cfg` and `cfg_attr` work as expected.".

## Important APIs/Data Structures
Declared items include `ignore_const_operand`, `ignore_const_operand_cfg_attr`, `const_operand`, `options`, `clobber_abi`, `first_template`, `true_and_false`, `false_and_true`, `main`. Assembly-facing structures include templates, operands, labels, register classes, options, `sym`/`const` operands, or companion assembler directives.

## Control Flow
Execution or checking enters `main`, where runtime assertions validate values, panics, or side effects; unsafe blocks exercise low-level operations that the test is meant to constrain; assembly macros either execute or force validation diagnostics.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `revisions: reva revb`
- `only-x86_64`
- `use std::arch::{asm, naked_asm}`
- `asm!`

## Integration Points
Revision directives make one source participate in multiple expected-output scenarios.

## Risks
unsafe or assembly-sensitive behavior may vary by target, backend, optimization level, or register validation changes.

## Test/Build Signals
Compiletest directives: revisions: reva revb; only-x86_64; run-pass. No inline diagnostic markers were detected; success is determined by directive mode and runtime assertions if present. Runtime assertions provide an additional pass/fail signal. The expected build signal is compile plus successful execution.
