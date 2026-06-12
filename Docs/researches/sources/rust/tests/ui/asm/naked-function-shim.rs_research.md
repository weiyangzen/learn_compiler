# Research: sources/rust/tests/ui/asm/naked-function-shim.rs

## Purpose
This UI test fixture exercises inline/global assembly parsing, validation, target gating, and codegen-facing diagnostics in `naked-function-shim.rs`. Its local comment context identifies the scenario as: "The indirect call will generate a shim that then calls the actual function. Test that".

## Important APIs/Data Structures
Declared items include `foo`, `main`, `MyTrait`. Important impl targets include `MyTrait for i32`. Assembly-facing structures include templates, operands, labels, register classes, options, `sym`/`const` operands, or companion assembler directives.

## Control Flow
Execution or checking enters `main`, where unsafe blocks exercise low-level operations that the test is meant to constrain; assembly macros either execute or force validation diagnostics.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `revisions: aarch64 x86_64`
- `[aarch64] compile-flags: --target aarch64-unknown-none`
- `[aarch64] needs-llvm-components: aarch64`
- `[x86_64] compile-flags: --target x86_64-unknown-none`
- `[x86_64] needs-llvm-components: x86`
- `ignore-backends: gcc`
- `#![feature(no_core, lang_items)]`
- `#![crate_type = "lib"]`
- `#![no_core]`
- `extern crate minicore`
- `use minicore::*`
- `asm!`

## Integration Points
It integrates with compiletest through explicit `//@ compile-flags` settings that select compiler modes. Revision directives make one source participate in multiple expected-output scenarios.

## Risks
unsafe or assembly-sensitive behavior may vary by target, backend, optimization level, or register validation changes.

## Test/Build Signals
Compiletest directives: build-pass; revisions: aarch64 x86_64; [aarch64] compile-flags: --target aarch64-unknown-none; [aarch64] needs-llvm-components: aarch64; [x86_64] compile-flags: --target x86_64-unknown-none; [x86_64] needs-llvm-components: x86; ignore-backends: gcc. No inline diagnostic markers were detected; success is determined by directive mode and runtime assertions if present. The expected build signal is successful checking/building without unexpected diagnostics.
