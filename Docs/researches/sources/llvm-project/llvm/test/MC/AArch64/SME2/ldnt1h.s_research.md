# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/ldnt1h.s

Source group: `group-006718-d5869322afa6`
Grouped report: `Docs/researches/groups/group-006718-d5869322afa6_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/ldnt1h.s`
This positive suite covers `ldnt1h`, again mirroring the temporal load tests but with the non-temporal opcode. It proves `pnN/z` predication, grouped destinations, `lsl #1` register offsets, and `mul vl` immediates. Study-wise, it confirms that the SME2 assembler treats temporal versus non-temporal grouped loads as mostly identical except for opcode bits.
