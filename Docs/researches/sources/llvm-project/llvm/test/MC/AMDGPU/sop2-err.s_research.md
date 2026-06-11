# Research: sources/llvm-project/llvm/test/MC/AMDGPU/sop2-err.s

Source group: `group-006899-af274a5bde2f`
Grouped report: `Docs/researches/groups/group-006899-af274a5bde2f_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/sop2-err.s`
Purpose: targeted negative tests for SOP2 literal rules and operand ordering. Important symbols/configuration: `GCN` checks assert the “only one unique literal operand is allowed” rule and invalid operand use in `s_cbranch_g_fork`. Dependencies/integration: catches assembler-side operand-policy enforcement before encoding. Risks/study notes: small file, but it documents one of the AMDGPU MC literal constraints very clearly.
