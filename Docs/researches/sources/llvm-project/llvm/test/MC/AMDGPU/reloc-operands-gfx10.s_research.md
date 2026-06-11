# Research: sources/llvm-project/llvm/test/MC/AMDGPU/reloc-operands-gfx10.s

Source group: `group-006899-af274a5bde2f`
Grouped report: `Docs/researches/groups/group-006899-af274a5bde2f_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/reloc-operands-gfx10.s`
Purpose: verifies use of relocatable expressions like `g0@abs32@lo` inside gfx10 VOP1/VOP2/VOP3 operands. Important symbols/configuration: `GFX10` checks require fixups at the correct byte offsets (`FK_Data_4`) for different operand positions. Dependencies/integration: ties parser acceptance of relocation modifiers to encoder operand placement in multiword instructions. Risks/study notes: good reference for which VOP operand slots can carry relocations and how that changes fixup offsets.
