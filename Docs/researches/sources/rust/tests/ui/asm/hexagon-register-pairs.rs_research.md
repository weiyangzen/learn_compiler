# Research: sources/rust/tests/ui/asm/hexagon-register-pairs.rs

## Purpose
This UI test fixture exercises inline/global assembly parsing, validation, target gating, and codegen-facing diagnostics in `hexagon-register-pairs.rs`. Its local comment context identifies the scenario as: "These are valid Hexagon register span notations, not labels".

## Important APIs/Data Structures
Declared items include `test_register_spans`. Assembly-facing structures include templates, operands, labels, register classes, options, `sym`/`const` operands, or companion assembler directives.

## Control Flow
The fixture defines helper functions (`test_register_spans`) that are reached through direct calls, auxiliary-crate use, or compile-time checking.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `compile-flags: --target hexagon-unknown-linux-musl -C target-feature=+hvx-length128b`
- `needs-llvm-components: hexagon`
- `ignore-backends: gcc`
- `#![feature(no_core, asm_experimental_arch)]`
- `#![crate_type = "lib"]`
- `#![no_core]`
- `extern crate minicore`
- `use minicore::*`
- `asm!`

## Integration Points
It integrates with compiletest through explicit `//@ compile-flags` settings that select compiler modes.

## Risks
unsafe or assembly-sensitive behavior may vary by target, backend, optimization level, or register validation changes; diagnostic text or span drift can break expected stderr without a semantic compiler regression.

## Test/Build Signals
Compiletest directives: compile-flags: --target hexagon-unknown-linux-musl -C target-feature=+hvx-length128b; needs-llvm-components: hexagon; ignore-backends: gcc. Inline diagnostic markers: ERROR=2, WARN=1. The expected build signal is matching compiler diagnostics.
