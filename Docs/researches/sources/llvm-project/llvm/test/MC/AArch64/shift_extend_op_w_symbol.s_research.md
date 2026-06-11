# Research: sources/llvm-project/llvm/test/MC/AArch64/shift_extend_op_w_symbol.s

Source group: `group-006754-1bb56b82b8cf`
Grouped report: `Docs/researches/groups/group-006754-1bb56b82b8cf_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/shift_extend_op_w_symbol.s`
Purpose: parser test that symbolic constants can be used in optional shift/extend operands where allowed.
Important symbols/configuration: `.set IMM2, 2`, `.equ IMM4, 4`; valid in `uxtb/uxth/uxtw/uxtx/sxt*`; invalid undefined `IMM3` in `lsl #IMM3`.
Dependencies/integration: checks expression evaluation in operand parser and exact diagnostic on undefined/non-constant shift immediates.
Risks/study notes: useful for distinguishing expression support in shift specifiers from plain immediates elsewhere.
