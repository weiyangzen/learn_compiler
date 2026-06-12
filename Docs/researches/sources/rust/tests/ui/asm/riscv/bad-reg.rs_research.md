# Research: sources/rust/tests/ui/asm/riscv/bad-reg.rs

## Purpose
This UI test fixture exercises inline/global assembly parsing, validation, target gating, and codegen-facing diagnostics in `bad-reg.rs`. Its local comment context identifies the scenario as: "Unlike riscv32e-registers.rs, this tests if the rustc can reject invalid registers".

## Important APIs/Data Structures
Declared items include `f`. Assembly-facing structures include templates, operands, labels, register classes, options, `sym`/`const` operands, or companion assembler directives.

## Control Flow
The fixture defines helper functions (`f`) that are reached through direct calls, auxiliary-crate use, or compile-time checking.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `revisions: riscv32i riscv32imafc riscv32gc riscv32e riscv64imac riscv64gc`
- `[riscv32i] compile-flags: --target riscv32i-unknown-none-elf`
- `[riscv32i] needs-llvm-components: riscv`
- `[riscv32imafc] compile-flags: --target riscv32imafc-unknown-none-elf`
- `[riscv32imafc] needs-llvm-components: riscv`
- `[riscv32gc] compile-flags: --target riscv32gc-unknown-linux-gnu`
- `[riscv32gc] needs-llvm-components: riscv`
- `[riscv32e] compile-flags: --target riscv32e-unknown-none-elf`
- `[riscv32e] needs-llvm-components: riscv`
- `[riscv64imac] compile-flags: --target riscv64imac-unknown-none-elf`
- `[riscv64imac] needs-llvm-components: riscv`
- `[riscv64gc] compile-flags: --target riscv64gc-unknown-linux-gnu`
- `[riscv64gc] needs-llvm-components: riscv`
- `ignore-backends: gcc`
- `#![crate_type = "lib"]`
- `#![feature(no_core)]`

## Integration Points
It integrates with compiletest through explicit `//@ compile-flags` settings that select compiler modes. Revision directives make one source participate in multiple expected-output scenarios.

## Risks
unsafe or assembly-sensitive behavior may vary by target, backend, optimization level, or register validation changes; diagnostic text or span drift can break expected stderr without a semantic compiler regression.

## Test/Build Signals
Compiletest directives: revisions: riscv32i riscv32imafc riscv32gc riscv32e riscv64imac riscv64gc; [riscv32i] compile-flags: --target riscv32i-unknown-none-elf; [riscv32i] needs-llvm-components: riscv; [riscv32imafc] compile-flags: --target riscv32imafc-unknown-none-elf; [riscv32imafc] needs-llvm-components: riscv; [riscv32gc] compile-flags: --target riscv32gc-unknown-linux-gnu; [riscv32gc] needs-llvm-components: riscv; [riscv32e] compile-flags: --target riscv32e-unknown-none-elf; [riscv32e] needs-llvm-components: riscv; [riscv64imac] compile-flags: --target riscv64imac-unknown-none-elf. Inline diagnostic markers: ERROR=35. The expected build signal is matching compiler diagnostics.
