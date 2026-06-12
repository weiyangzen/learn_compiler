# Research: sources/rust-clippy/clippy_lints/src/pointers_in_nomem_asm_block.rs

## Purpose
Detects pointer-like operands passed into inline `asm!` blocks marked with `options(nomem)`.

## Important APIs/Data Structures
Defines `POINTERS_IN_NOMEM_ASM_BLOCK`. Helpers are `check_asm`, `has_in_operand_pointer`, and `additional_notes`.

## Control Flow
`check_expr` delegates inline assembly expressions. `check_asm` returns unless `NOMEM` is present, filters input-capable operands whose expression type is any pointer, and reports all operand spans together.

## Dependencies
Uses rustc inline asm HIR, `InlineAsmOptions::NOMEM`, `InlineAsmOperand`, type query `is_any_ptr`, spans, and diagnostic notes.

## Integration Points
Standalone late lint pass.

## Risks
Function pointers are treated as pointer-like because they can imply memory reads. Output-only, const, symbol, and label operands are ignored.

## Test/Build Signals
Tests should cover `In`, `InOut`, `SplitInOut`, raw pointers, references, function pointers, non-pointer inputs, missing `nomem`, and ignored operand kinds.
