# Research: sources/llvm-project/llvm/test/MC/AMDGPU/expressions-gfx10.s

Source group: `group-006755-35947b204b81`
Grouped report: `Docs/researches/groups/group-006755-35947b204b81_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/expressions-gfx10.s`
Purpose: expression-handling test focused on GFX10 literal/relocatable operands. Important symbols are constant-expression operands, relocatable symbols `u`/`u1`, and errors enforcing “only one unique literal operand is allowed.” Dependencies are MC expression folding, fixup-kind selection (`FK_PCRel_4`, `FK_Data_4`), literal classification, and GFX10 instruction operand rules. Integration role: verifies how symbolic and arithmetic expressions enter encoded instructions without violating literal-count restrictions. Risks/study notes: relocatable expressions are counted as literals; that rule is central and easy to regress in operand-folding changes.
