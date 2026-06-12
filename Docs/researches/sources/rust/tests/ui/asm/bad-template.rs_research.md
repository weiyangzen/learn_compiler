# Research: sources/rust/tests/ui/asm/bad-template.rs

## Purpose
This UI test fixture exercises inline/global assembly parsing, validation, target gating, and codegen-facing diagnostics in `bad-template.rs`. It is a negative diagnostic fixture with expected compiler errors annotated inline.

## Important APIs/Data Structures
Declared items include `main`, `FOO`. Assembly-facing structures include templates, operands, labels, register classes, options, `sym`/`const` operands, or companion assembler directives.

## Control Flow
Execution or checking enters `main`, where unsafe blocks exercise low-level operations that the test is meant to constrain; assembly macros either execute or force validation diagnostics.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `revisions: x86_64 aarch64`
- `reference: asm.template-modifiers.only-one`
- `[x86_64] compile-flags: --target x86_64-unknown-linux-gnu`
- `[aarch64] compile-flags: --target aarch64-unknown-linux-gnu`
- `[x86_64] needs-llvm-components: x86`
- `[aarch64] needs-llvm-components: aarch64`
- `ignore-backends: gcc`
- `#![feature(no_core)]`
- `#![no_core]`
- `extern crate minicore`
- `use minicore::*`
- `asm!`
- `global_asm!`

## Integration Points
It integrates with compiletest through explicit `//@ compile-flags` settings that select compiler modes. Revision directives make one source participate in multiple expected-output scenarios.

## Risks
unsafe or assembly-sensitive behavior may vary by target, backend, optimization level, or register validation changes; diagnostic text or span drift can break expected stderr without a semantic compiler regression.

## Test/Build Signals
Compiletest directives: revisions: x86_64 aarch64; reference: asm.template-modifiers.only-one; [x86_64] compile-flags: --target x86_64-unknown-linux-gnu; [aarch64] compile-flags: --target aarch64-unknown-linux-gnu; [x86_64] needs-llvm-components: x86; [aarch64] needs-llvm-components: aarch64; ignore-backends: gcc. Inline diagnostic markers: ERROR=22, WARN=1. The expected build signal is matching compiler diagnostics.
