# Research: sources/llvm-project/llvm/test/MC/AArch64/FP8/luti2.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/FP8/luti2.s`
Purpose: positive encoding/disassembly test for vector `luti2`. Important forms cover `.16b` and `.8h` variants with explicit lane indices, plus feature-gating and unknown decoding. Dependencies/integration: `llvm-mc`, `llvm-objdump`, `+lut`. Risks/study notes: useful for opcode layout of LUT instructions outside SME.
