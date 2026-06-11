# Research: sources/llvm-project/llvm/test/MC/Mips/micromips-loadstore-unaligned.s

Source group: `group-006923-802c10058220`
Grouped report: `Docs/researches/groups/group-006923-802c10058220_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/micromips-loadstore-unaligned.s`
- Purpose: verifies unaligned word access encodings in microMIPS.
- Important symbols/config: tests `lwl`, `lwr`, `swl`, `swr` with endian-specific byte layouts under `-mattr=micromips`.
- Integration/risk/study notes: narrow but important because these opcodes are later feature-gated in r6 negative tests; this file establishes the pre-r6 baseline behavior.
