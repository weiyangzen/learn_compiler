# Research: sources/rust/tests/ui/asm/global-asm-isnt-really-a-mir-body.rs

## Purpose
This UI test fixture exercises inline/global assembly parsing, validation, target gating, and codegen-facing diagnostics in `global-asm-isnt-really-a-mir-body.rs`. Its local comment context identifies the scenario as: "Make sure we don't try to emit MIR for it.".

## Important APIs/Data Structures
Declared items include `foo`, `main`. Assembly-facing structures include templates, operands, labels, register classes, options, `sym`/`const` operands, or companion assembler directives.

## Control Flow
Execution or checking enters `main`, where unsafe blocks exercise low-level operations that the test is meant to constrain; assembly macros either execute or force validation diagnostics.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `revisions: emit_mir instrument cfi`
- `compile-flags: -C unsafe-allow-abi-mismatch=sanitizer`
- `[emit_mir] compile-flags: --emit=mir`
- `[instrument] compile-flags: -Cinstrument-coverage -Zno-profiler-runtime`
- `[instrument] only-linux`
- `[cfi] compile-flags: -Zsanitizer=cfi -Ccodegen-units=1 -Clto -Ctarget-feature=-crt-static -Clink-dead-code=true`
- `[cfi] needs-sanitizer-cfi`
- `[cfi] only-linux`
- `needs-asm-support`
- `ignore-backends: gcc`
- `use std::arch::global_asm`
- `asm!`
- `global_asm!`

## Integration Points
It integrates with compiletest through explicit `//@ compile-flags` settings that select compiler modes. Revision directives make one source participate in multiple expected-output scenarios.

## Risks
unsafe or assembly-sensitive behavior may vary by target, backend, optimization level, or register validation changes.

## Test/Build Signals
Compiletest directives: revisions: emit_mir instrument cfi; compile-flags: -C unsafe-allow-abi-mismatch=sanitizer; [emit_mir] compile-flags: --emit=mir; [instrument] compile-flags: -Cinstrument-coverage -Zno-profiler-runtime; [instrument] only-linux; [cfi] compile-flags: -Zsanitizer=cfi -Ccodegen-units=1 -Clto -Ctarget-feature=-crt-static -Clink-dead-code=true; [cfi] needs-sanitizer-cfi; [cfi] only-linux; build-pass; needs-asm-support. No inline diagnostic markers were detected; success is determined by directive mode and runtime assertions if present. The expected build signal is successful checking/building without unexpected diagnostics.
