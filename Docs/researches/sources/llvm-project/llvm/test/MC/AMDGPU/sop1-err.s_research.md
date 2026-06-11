# Research: sources/llvm-project/llvm/test/MC/AMDGPU/sop1-err.s

Source group: `group-006899-af274a5bde2f`
Grouped report: `Docs/researches/groups/group-006899-af274a5bde2f_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/sop1-err.s`
Purpose: negative tests for SOP1 operand parsing and destination/source class validation. Important symbols/configuration: `GCN` and `VI` diagnostics cover malformed operands, wrong register classes, bad alignment, unavailable high SGPRs, and invalid `s_setpc_b64` operands. Dependencies/integration: exercises generic SOP1 parsing rules independent of more complex families. Risks/study notes: useful for precise error wording around single-operand scalar instructions.
