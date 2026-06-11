# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/rdffrs.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/rdffrs.s`
Positive test for `rdffrs`; only predicated `.b` forms are encoded and the feature gate is `sve` only, matching `rdffr`’s non-SME availability. It locks the specific opcode bytes for the “set FFR” read variant and disassembler spelling.
