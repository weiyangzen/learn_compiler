# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/zvksh.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvksh.s`
Purpose: Positive coverage for SM3 hash instructions.
Important symbols/configuration: Requires `+zve32x,+zvksh`; tests `vsm3c.vi` and `vsm3me.vv`, including one case where `vs1` may overlap `vd`.
Dependencies/integration: Encodes a subtle operand rule: `vs1` overlap is allowed for `vsm3me.vv`, but `vs2` overlap is not.
Risks/study notes: The comment documenting allowed `vs1` overlap is the key semantic detail here.
