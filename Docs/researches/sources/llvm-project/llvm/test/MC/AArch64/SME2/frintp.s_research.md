# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/frintp.s

Source group: `group-006718-d5869322afa6`
Grouped report: `Docs/researches/groups/group-006718-d5869322afa6_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/frintp.s`
This file positively covers `frintp` encodings for pair and quad `.s` vector lists. The test matrix is small but complete enough to validate canonical list printing, missing-feature rejection, and the opcode bytes themselves. It fits into the SME2 rounding-instruction family as another opcode-isolation test sharing common operand grammar.
