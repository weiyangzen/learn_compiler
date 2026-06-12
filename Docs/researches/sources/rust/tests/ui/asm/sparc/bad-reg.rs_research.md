# Research: sources/rust/tests/ui/asm/sparc/bad-reg.rs

## Purpose
This UI test fixture exercises inline/global assembly parsing, validation, target gating, and codegen-facing diagnostics in `bad-reg.rs`. Its local comment context identifies the scenario as: "Unsupported registers".

## Important APIs/Data Structures
Declared items include `f`. Assembly-facing structures include templates, operands, labels, register classes, options, `sym`/`const` operands, or companion assembler directives.

## Control Flow
The fixture defines helper functions (`f`) that are reached through direct calls, auxiliary-crate use, or compile-time checking.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `revisions: sparc sparcv8plus sparc64`
- `[sparc] compile-flags: --target sparc-unknown-none-elf`
- `[sparc] needs-llvm-components: sparc`
- `[sparcv8plus] compile-flags: --target sparc-unknown-linux-gnu`
- `[sparcv8plus] needs-llvm-components: sparc`
- `[sparc64] compile-flags: --target sparc64-unknown-linux-gnu`
- `[sparc64] needs-llvm-components: sparc`
- `ignore-backends: gcc`
- `#![crate_type = "rlib"]`
- `#![feature(no_core, asm_experimental_arch)]`
- `#![no_core]`
- `extern crate minicore`
- `use minicore::*`
- `asm!`

## Integration Points
It integrates with compiletest through explicit `//@ compile-flags` settings that select compiler modes. Revision directives make one source participate in multiple expected-output scenarios.

## Risks
unsafe or assembly-sensitive behavior may vary by target, backend, optimization level, or register validation changes; diagnostic text or span drift can break expected stderr without a semantic compiler regression.

## Test/Build Signals
Compiletest directives: revisions: sparc sparcv8plus sparc64; [sparc] compile-flags: --target sparc-unknown-none-elf; [sparc] needs-llvm-components: sparc; [sparcv8plus] compile-flags: --target sparc-unknown-linux-gnu; [sparcv8plus] needs-llvm-components: sparc; [sparc64] compile-flags: --target sparc64-unknown-linux-gnu; [sparc64] needs-llvm-components: sparc; ignore-backends: gcc. Inline diagnostic markers: ERROR=15. The expected build signal is matching compiler diagnostics.
