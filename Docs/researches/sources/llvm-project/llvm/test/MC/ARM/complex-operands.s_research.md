# Research: sources/llvm-project/llvm/test/MC/ARM/complex-operands.s

Source group: `group-006904-9940c102c07f`
Grouped report: `Docs/researches/groups/group-006904-9940c102c07f_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/complex-operands.s`
- Purpose: verifies complex expressions inside ARM immediate operand modifiers survive parsing and print canonically.
- Important symbols/config: data block `.L_table_begin`/`.L_table_end`; both `arm_function` and `thumb_function` use `mov r0, #:lower16:((.L_table_end - .L_table_begin) >> 2)` before `blx return`.
- Dependencies/integration: tests expression folding plus ARM-specific `:lower16:` syntax across ARM and Thumb functions.
- Risks/study notes: important example that MC should preserve complex symbolic structure in asm output rather than prematurely simplify formatting.
