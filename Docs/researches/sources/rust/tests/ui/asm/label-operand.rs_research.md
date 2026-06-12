# Research: sources/rust/tests/ui/asm/label-operand.rs

## Purpose
This UI test fixture exercises inline/global assembly parsing, validation, target gating, and codegen-facing diagnostics in `label-operand.rs`. It is a positive fixture that should compile, check, or run under the stated directives.

## Important APIs/Data Structures
Declared items include `make_true`, `main`. Assembly-facing structures include templates, operands, labels, register classes, options, `sym`/`const` operands, or companion assembler directives.

## Control Flow
Execution or checking enters `main`, where runtime assertions validate values, panics, or side effects; unsafe blocks exercise low-level operations that the test is meant to constrain; assembly macros either execute or force validation diagnostics.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `revisions: aarch64 arm arm64ec riscv32 riscv64 x86 x86_64`
- `needs-asm-support`
- `[aarch64] only-aarch64`
- `[arm64ec] only-arm64ec`
- `[arm] only-arm`
- `[riscv32] only-riscv32`
- `[riscv64] only-riscv64`
- `[x86] only-x86`
- `[x86_64] only-x86_64`
- `core::arch::asm`
- `asm!`

## Integration Points
Revision directives make one source participate in multiple expected-output scenarios.

## Risks
unsafe or assembly-sensitive behavior may vary by target, backend, optimization level, or register validation changes.

## Test/Build Signals
Compiletest directives: run-pass; revisions: aarch64 arm arm64ec riscv32 riscv64 x86 x86_64; needs-asm-support; [aarch64] only-aarch64; [arm64ec] only-arm64ec; [arm] only-arm; [riscv32] only-riscv32; [riscv64] only-riscv64; [x86] only-x86; [x86_64] only-x86_64. No inline diagnostic markers were detected; success is determined by directive mode and runtime assertions if present. Runtime assertions provide an additional pass/fail signal. The expected build signal is compile plus successful execution.
