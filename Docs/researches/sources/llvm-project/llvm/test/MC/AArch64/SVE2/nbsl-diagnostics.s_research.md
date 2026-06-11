# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/nbsl-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/nbsl-diagnostics.s`
Purpose: negative tests for `nbsl`, enforcing equal element widths across all operands, destination/source identity on the first two operands, and rejecting predicated `movprfx` before the instruction. Integration role is semantic validation for a four-operand bitwise select-like instruction. Study note: the first source operand must exactly alias the destination, which is the key non-obvious rule.
