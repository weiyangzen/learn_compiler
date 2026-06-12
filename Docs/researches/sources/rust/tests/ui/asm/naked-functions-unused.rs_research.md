# Research: sources/rust/tests/ui/asm/naked-functions-unused.rs

## Purpose
This UI test fixture exercises inline/global assembly parsing, validation, target gating, and codegen-facing diagnostics in `naked-functions-unused.rs`. It is a negative diagnostic fixture with expected compiler errors annotated inline.

## Important APIs/Data Structures
Declared items include `trait_associated`, `trait_method`, `function`, `associated`, `method`, `Normal`, `Naked`, `Trait`. Important impl targets include `Normal`, `super::Trait for Normal`, `Naked`, `super::Trait for Naked`. Assembly-facing structures include templates, operands, labels, register classes, options, `sym`/`const` operands, or companion assembler directives.

## Control Flow
The fixture defines helper functions (`trait_associated`, `trait_method`, `function`, `associated`, `method`, `trait_associated`, `trait_method`, `function`) that are reached through direct calls, auxiliary-crate use, or compile-time checking.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `revisions: x86_64 aarch64`
- `needs-asm-support`
- `[x86_64] only-x86_64`
- `[aarch64] only-aarch64`
- `#![deny(unused)]`
- `#![crate_type = "lib"]`
- `use std::arch::asm`
- `use std::arch::naked_asm`
- `asm!`

## Integration Points
Revision directives make one source participate in multiple expected-output scenarios.

## Risks
unsafe or assembly-sensitive behavior may vary by target, backend, optimization level, or register validation changes; diagnostic text or span drift can break expected stderr without a semantic compiler regression.

## Test/Build Signals
Compiletest directives: revisions: x86_64 aarch64; needs-asm-support; [x86_64] only-x86_64; [aarch64] only-aarch64. Inline diagnostic markers: ERROR=10. The expected build signal is matching compiler diagnostics.
