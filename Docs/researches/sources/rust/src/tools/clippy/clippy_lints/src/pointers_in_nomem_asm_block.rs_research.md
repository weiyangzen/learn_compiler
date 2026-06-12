# Research: sources/rust/src/tools/clippy/clippy_lints/src/pointers_in_nomem_asm_block.rs

## Purpose

Detects inline `asm!` blocks with the `nomem` option that still receive pointer-typed input operands.

## Important APIs/Data Structures

`PointersInNomemAsmBlock` is a late lint pass. Helpers include `check_asm`, `has_in_operand_pointer`, and `additional_notes`.

## Control Flow

The pass finds `ExprKind::InlineAsm`, checks whether `InlineAsmOptions::NOMEM` is set, scans input-like operands for pointer-typed expressions, and emits a diagnostic with notes explaining that `nomem` promises no memory reads or writes.

## Dependencies

Depends on rustc HIR inline assembly nodes, AST inline assembly options, operand type checking, and Clippy diagnostics.

## Integration Points

Standalone late pass over expressions. It integrates with rustc's inline-assembly representation rather than parsing assembly templates.

## Risks

The analysis is conservative: passing a pointer may be harmless if used only as an integer, but it is suspicious under `nomem`. It does not interpret assembly text.

## Test/Build Signals

Signals include UI tests for `in`, `inout`, and other operand kinds, pointer vs integer inputs, `nomem` absent, and diagnostic notes.
