# Research: sources/llvm-project/llvm/test/MC/AArch64/FP8_SME2/lut.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SME2/lut.s`
Purpose: positive encoding/disassembly test for SME2p1 `luti4` using the `zt0` table register. Important coverage includes contiguous four-vector destinations and strided `{z0.b, z4.b, z8.b, z12.b}` style destinations. Dependencies/integration: `llvm-mc`, `llvm-objdump`, `+sme2p1,+sme-lutv2`. Risks/study notes: this is distinct from the non-SME vector LUT tests because the table source is `zt0`.
