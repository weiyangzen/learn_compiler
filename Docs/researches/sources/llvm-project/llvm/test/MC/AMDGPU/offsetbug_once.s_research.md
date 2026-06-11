# Research: sources/llvm-project/llvm/test/MC/AMDGPU/offsetbug_once.s

Source group: `group-006899-af274a5bde2f`
Grouped report: `Docs/researches/groups/group-006899-af274a5bde2f_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/offsetbug_once.s`
Purpose: regression test for one long forward SOPP branch offset calculation on gfx10. Important symbols/configuration: `s_cbranch_vccnz BB0_1` is checked both as a fixup in `-show-encoding` output and as a resolved opcode `BF870040` in disassembly. Dependencies/integration: depends on branch fixup kind `fixup_si_sopp_br` and correct final instruction-distance accounting through many `s_nop` fillers. Risks/study notes: the dense nop padding indicates this was guarding an off-by-one or range-counting bug; the exact encoded offset is the real invariant.
