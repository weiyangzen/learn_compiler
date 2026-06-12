# Research: sources/rust/tests/ui/asm/aarch64/bad-reg.rs

## Purpose
This UI test fixture exercises inline/global assembly parsing, validation, target gating, and codegen-facing diagnostics in `bad-reg.rs`. Its local comment context identifies the scenario as: "Bad register/register class".

## Important APIs/Data Structures
Declared items include `main`. Assembly-facing structures include templates, operands, labels, register classes, options, `sym`/`const` operands, or companion assembler directives.

## Control Flow
Execution or checking enters `main`, where unsafe blocks exercise low-level operations that the test is meant to constrain; assembly macros either execute or force validation diagnostics.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `compile-flags: --target aarch64-unknown-linux-gnu -C target-feature=+neon`
- `needs-llvm-components: aarch64`
- `ignore-backends: gcc`
- `#![crate_type = "lib"]`
- `#![feature(no_core)]`
- `#![no_core]`
- `extern crate minicore`
- `use minicore::*`
- `asm!`

## Integration Points
It integrates with compiletest through explicit `//@ compile-flags` settings that select compiler modes.

## Risks
unsafe or assembly-sensitive behavior may vary by target, backend, optimization level, or register validation changes; diagnostic text or span drift can break expected stderr without a semantic compiler regression.

## Test/Build Signals
Compiletest directives: compile-flags: --target aarch64-unknown-linux-gnu -C target-feature=+neon; needs-llvm-components: aarch64; ignore-backends: gcc. Inline diagnostic markers: ERROR=20. The expected build signal is matching compiler diagnostics.
