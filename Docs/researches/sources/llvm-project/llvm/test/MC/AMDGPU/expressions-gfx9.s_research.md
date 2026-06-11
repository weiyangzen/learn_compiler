# Research: sources/llvm-project/llvm/test/MC/AMDGPU/expressions-gfx9.s

Source group: `group-006755-35947b204b81`
Grouped report: `Docs/researches/groups/group-006755-35947b204b81_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/expressions-gfx9.s`
Purpose: GFX9-specific expression tests around SDWA and packed modifiers. Important cases prove relocatable expressions are illegal inside `sext(...)` SDWA modifiers, while constant expressions are valid in `sext`, `op_sel`, and `neg_lo`. Dependencies are SDWA absolute-expression requirements, constant folding, and packed modifier parsing. Integration role: defines the boundary between acceptable folded constants and forbidden relocatable forms in modifier contexts. Risks/study notes: useful for understanding that modifier subgrammars are stricter than ordinary literal operands.
