# Research: sources/rust/tests/ui/asm/x86_64/bad-reg.rs

## Purpose
This UI test fixture exercises inline/global assembly parsing, validation, target gating, and codegen-facing diagnostics in `bad-reg.rs`. Its local comment context identifies the scenario as: "Bad register/register class".

## Important APIs/Data Structures
Declared items include `main`. Assembly-facing structures include templates, operands, labels, register classes, options, `sym`/`const` operands, or companion assembler directives.

## Control Flow
Execution or checking enters `main`, where unsafe blocks exercise low-level operations that the test is meant to constrain; assembly macros either execute or force validation diagnostics.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `revisions: stable experimental_reg`
- `compile-flags: --target x86_64-unknown-linux-gnu -C target-feature=+avx2,+avx512f`
- `needs-llvm-components: x86`
- `#![crate_type = "lib"]`
- `#![feature(no_core)]`
- `#![no_core]`
- `extern crate minicore`
- `use minicore::*`
- `asm!`

## Integration Points
It integrates with compiletest through explicit `//@ compile-flags` settings that select compiler modes. Revision directives make one source participate in multiple expected-output scenarios.

## Risks
unsafe or assembly-sensitive behavior may vary by target, backend, optimization level, or register validation changes; diagnostic text or span drift can break expected stderr without a semantic compiler regression.

## Test/Build Signals
Compiletest directives: revisions: stable experimental_reg; compile-flags: --target x86_64-unknown-linux-gnu -C target-feature=+avx2,+avx512f; needs-llvm-components: x86. Inline diagnostic markers: ERROR=36. The expected build signal is matching compiler diagnostics.
