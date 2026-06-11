# Research: sources/llvm-project/llvm/test/MC/AMDGPU/smem-err.s

Source group: `group-006899-af274a5bde2f`
Grouped report: `Docs/researches/groups/group-006899-af274a5bde2f_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/smem-err.s`
Purpose: negative tests for illegal destinations/sources in SMEM instructions, especially special registers like `exec_*` and `m0`. Important symbols/configuration: all checks use `NOVI` and expect “invalid operand for instruction” for loads/stores and timing instructions targeting forbidden registers. Dependencies/integration: isolates operand-class validation for scalar memory instructions on VI syntax. Risks/study notes: useful boundary reference for what special registers cannot participate in SMEM despite being scalar registers elsewhere.
