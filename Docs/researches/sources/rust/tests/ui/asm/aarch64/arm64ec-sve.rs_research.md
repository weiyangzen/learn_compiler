# Research: sources/rust/tests/ui/asm/aarch64/arm64ec-sve.rs

## Purpose
This UI test fixture exercises inline/global assembly parsing, validation, target gating, and codegen-facing diagnostics in `arm64ec-sve.rs`. Its local comment context identifies the scenario as: "SVE cannot be used for Arm64EC".

## Important APIs/Data Structures
Declared items include `f`. Assembly-facing structures include templates, operands, labels, register classes, options, `sym`/`const` operands, or companion assembler directives.

## Control Flow
The fixture defines helper functions (`f`) that are reached through direct calls, auxiliary-crate use, or compile-time checking.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `compile-flags: --target arm64ec-pc-windows-msvc`
- `needs-llvm-components: aarch64`
- `ignore-backends: gcc`
- `#![crate_type = "rlib"]`
- `#![feature(no_core)]`
- `#![no_core]`
- `extern crate minicore`
- `use minicore::*`
- `asm!`

## Integration Points
It integrates with compiletest through explicit `//@ compile-flags` settings that select compiler modes.

## Risks
unsafe or assembly-sensitive behavior may vary by target, backend, optimization level, or register validation changes; diagnostic text or span drift can break expected stderr without a semantic compiler regression.

## Test/Build Signals
Compiletest directives: compile-flags: --target arm64ec-pc-windows-msvc; needs-llvm-components: aarch64; ignore-backends: gcc. Inline diagnostic markers: ERROR=2. The expected build signal is matching compiler diagnostics.
