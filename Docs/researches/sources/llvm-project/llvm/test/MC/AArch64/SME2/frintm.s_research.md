# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/frintm.s

Source group: `group-006718-d5869322afa6`
Grouped report: `Docs/researches/groups/group-006718-d5869322afa6_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/frintm.s`
This file positively tests the SME2 `frintm` opcode over 2-lane and 4-lane `.s` vector lists. It uses the standard MC/objdump/FileCheck pipeline to prove encoding bytes, feature gating, and stable disassembly spelling. Study-wise, it is best read as “same operand grammar as `frinta`, different opcode field.”
