# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop2_aliases-fake16.s

Source group: `group-006760-ce75bbdc6756`
Grouped report: `Docs/researches/groups/group-006760-ce75bbdc6756_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop2_aliases-fake16.s`
Alias test proving legacy mnemonics `v_min_f*`/`v_max_f*` assemble to `v_min_num_*`/`v_max_num_*` on gfx1170 under fake16 mode. Its integration role is printer/parser compatibility rather than new opcode coverage, and the risk is mostly alias-policy churn.
