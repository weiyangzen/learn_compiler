# Research: sources/llvm-project/llvm/test/MC/AMDGPU/offsetbug_twice.s

Source group: `group-006899-af274a5bde2f`
Grouped report: `Docs/researches/groups/group-006899-af274a5bde2f_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/offsetbug_twice.s`
Purpose: larger regression for multiple forward and backward SOPP branches in one function, including a `v_nop` among many scalar nops. Important symbols/configuration: three branch sites are checked, including a late backward `s_cbranch_vccnz BB0_2` resolving to `BF870003`. Dependencies/integration: exercises fixup stability when later branch insertions should not perturb earlier resolved distances incorrectly. Risks/study notes: this is the strongest branch-offset stress case in the set; the mixed forward/backward edges and the lone vector instruction suggest prior bugs in instruction sizing or pass ordering.
