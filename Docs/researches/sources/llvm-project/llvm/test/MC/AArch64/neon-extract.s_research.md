# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-extract.s

Source group: `group-006753-1611c6cd49de`
Grouped report: `Docs/researches/groups/group-006753-1611c6cd49de_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-extract.s`
Purpose: minimal MC encoding test for `ext` bitwise extract on `8b` and `16b` vectors. Important config is `llvm-mc -triple=arm64 -mattr=+neon -show-encoding | FileCheck`; dependency surface is just NEON enablement and FileCheck’s exact byte expectations. Integration role is a smoke test for documented syntax and opcode bytes; risk is narrow coverage because it only checks one immediate (`#3`) and one register tuple, so lane/imm boundary issues would not be caught. Study note: compare the final opcode byte `0x2e` vs `0x6e` to see the arrangement-size split.
