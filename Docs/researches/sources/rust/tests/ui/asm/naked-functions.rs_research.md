# Research: sources/rust/tests/ui/asm/naked-functions.rs

## Purpose
This UI test fixture exercises inline/global assembly parsing, validation, target gating, and codegen-facing diagnostics in `naked-functions.rs`. Its local comment context identifies the scenario as: "/ a doc comment".

## Important APIs/Data Structures
Declared items include `inline_asm_macro`, `global_asm_macro`, `patterns`, `inc`, `inc_asm`, `inc_closure`, `unsupported_operands`, `missing_assembly`, `too_many_asm_blocks`, `outer`. Assembly-facing structures include templates, operands, labels, register classes, options, `sym`/`const` operands, or companion assembler directives.

## Control Flow
The fixture defines helper functions (`inline_asm_macro`, `global_asm_macro`, `patterns`, `inc`, `inc_asm`, `inc_closure`, `unsupported_operands`, `missing_assembly`) that are reached through direct calls, auxiliary-crate use, or compile-time checking.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `needs-asm-support`
- `ignore-nvptx64`
- `ignore-spirv`
- `#![feature(asm_unwind, linkage, rustc_attrs, cfg_target_object_format)]`
- `#![crate_type = "lib"]`
- `use std::arch::{asm, global_asm, naked_asm}`
- `asm!`
- `global_asm!`

## Integration Points
It integrates with the Rust UI `asm` suite through compiletest directives and `//~` annotations.

## Risks
unsafe or assembly-sensitive behavior may vary by target, backend, optimization level, or register validation changes; diagnostic text or span drift can break expected stderr without a semantic compiler regression.

## Test/Build Signals
Compiletest directives: needs-asm-support; ignore-nvptx64; ignore-spirv. Inline diagnostic markers: ERROR=26. The expected build signal is matching compiler diagnostics.
