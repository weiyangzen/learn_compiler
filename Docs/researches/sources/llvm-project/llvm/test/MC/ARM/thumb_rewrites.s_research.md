# Research: sources/llvm-project/llvm/test/MC/ARM/thumb_rewrites.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumb_rewrites.s`
Purpose: checks Thumb canonical rewrites and aliases for arithmetic/logical instructions, often collapsing three-operand forms into architectural two-operand Thumb spellings. Key examples are `add`, `adds`, `subs`, `ands`, `eors`, `rors`, and `sp` special cases. Study note: useful for understanding how the assembler normalizes user syntax to encodable Thumb1 forms.
