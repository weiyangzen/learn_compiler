# Research: sources/llvm-project/llvm/test/MC/AMDGPU/offsetbug_one_and_one.s

Source group: `group-006899-af274a5bde2f`
Grouped report: `Docs/researches/groups/group-006899-af274a5bde2f_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/offsetbug_one_and_one.s`
Purpose: regression for two nearby forward SOPP branches whose offsets must be resolved independently. Important symbols/configuration: `s_cbranch_vccnz BB0_1` and `s_cbranch_execz BB0_3` are each checked for both unresolved fixups and final branch encodings `BF870041` / `BF880040`. Dependencies/integration: stresses branch offset computation when one branch target lies inside the span of another branch. Risks/study notes: the test is mainly about exact instruction counting after multiple fixups, not opcode semantics.
