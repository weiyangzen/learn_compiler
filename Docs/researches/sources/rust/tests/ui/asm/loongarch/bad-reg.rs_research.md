# Research: sources/rust/tests/ui/asm/loongarch/bad-reg.rs

## Purpose
This UI test fixture exercises inline/global assembly parsing, validation, target gating, and codegen-facing diagnostics in `bad-reg.rs`. Its local comment context identifies the scenario as: "Unsupported registers".

## Important APIs/Data Structures
Declared items include `f`. Assembly-facing structures include templates, operands, labels, register classes, options, `sym`/`const` operands, or companion assembler directives.

## Control Flow
The fixture defines helper functions (`f`) that are reached through direct calls, auxiliary-crate use, or compile-time checking.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `revisions: loongarch32_ilp32d loongarch32_ilp32s loongarch64_lp64d loongarch64_lp64s`
- `[loongarch32_ilp32d] compile-flags: --target loongarch32-unknown-none`
- `[loongarch32_ilp32d] needs-llvm-components: loongarch`
- `[loongarch32_ilp32s] compile-flags: --target loongarch32-unknown-none-softfloat`
- `[loongarch32_ilp32s] needs-llvm-components: loongarch`
- `[loongarch64_lp64d] compile-flags: --target loongarch64-unknown-linux-gnu`
- `[loongarch64_lp64d] needs-llvm-components: loongarch`
- `[loongarch64_lp64s] compile-flags: --target loongarch64-unknown-none-softfloat`
- `[loongarch64_lp64s] needs-llvm-components: loongarch`
- `ignore-backends: gcc`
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
Compiletest directives: revisions: loongarch32_ilp32d loongarch32_ilp32s loongarch64_lp64d loongarch64_lp64s; [loongarch32_ilp32d] compile-flags: --target loongarch32-unknown-none; [loongarch32_ilp32d] needs-llvm-components: loongarch; [loongarch32_ilp32s] compile-flags: --target loongarch32-unknown-none-softfloat; [loongarch32_ilp32s] needs-llvm-components: loongarch; [loongarch64_lp64d] compile-flags: --target loongarch64-unknown-linux-gnu; [loongarch64_lp64d] needs-llvm-components: loongarch; [loongarch64_lp64s] compile-flags: --target loongarch64-unknown-none-softfloat; [loongarch64_lp64s] needs-llvm-components: loongarch; ignore-backends: gcc. Inline diagnostic markers: ERROR=10. The expected build signal is matching compiler diagnostics.
