# Research: sources/rust/tests/ui/asm/riscv/riscv32e-registers.rs

## Purpose
This UI test fixture exercises inline/global assembly parsing, validation, target gating, and codegen-facing diagnostics in `riscv32e-registers.rs`. Its local comment context identifies the scenario as: "Test that loads into registers x16..=x31 are never generated for riscv32{e,em,emc} targets".

## Important APIs/Data Structures
Declared items include `registers`. Assembly-facing structures include templates, operands, labels, register classes, options, `sym`/`const` operands, or companion assembler directives.

## Control Flow
The fixture defines helper functions (`registers`) that are reached through direct calls, auxiliary-crate use, or compile-time checking.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `revisions: riscv32e riscv32em riscv32emc`
- `compile-flags: --crate-type=rlib`
- `[riscv32e] needs-llvm-components: riscv`
- `[riscv32e] compile-flags: --target=riscv32e-unknown-none-elf`
- `[riscv32em] needs-llvm-components: riscv`
- `[riscv32em] compile-flags: --target=riscv32em-unknown-none-elf`
- `[riscv32emc] needs-llvm-components: riscv`
- `[riscv32emc] compile-flags: --target=riscv32emc-unknown-none-elf`
- `ignore-backends: gcc`
- `#![no_core]`
- `#![feature(no_core)]`
- `extern crate minicore`
- `use minicore::*`
- `asm!`

## Integration Points
It integrates with compiletest through explicit `//@ compile-flags` settings that select compiler modes. Revision directives make one source participate in multiple expected-output scenarios.

## Risks
unsafe or assembly-sensitive behavior may vary by target, backend, optimization level, or register validation changes; diagnostic text or span drift can break expected stderr without a semantic compiler regression.

## Test/Build Signals
Compiletest directives: revisions: riscv32e riscv32em riscv32emc; compile-flags: --crate-type=rlib; [riscv32e] needs-llvm-components: riscv; [riscv32e] compile-flags: --target=riscv32e-unknown-none-elf; [riscv32em] needs-llvm-components: riscv; [riscv32em] compile-flags: --target=riscv32em-unknown-none-elf; [riscv32emc] needs-llvm-components: riscv; [riscv32emc] compile-flags: --target=riscv32emc-unknown-none-elf; ignore-backends: gcc. Inline diagnostic markers: ERROR=16, NOTE=16. The expected build signal is matching compiler diagnostics.
