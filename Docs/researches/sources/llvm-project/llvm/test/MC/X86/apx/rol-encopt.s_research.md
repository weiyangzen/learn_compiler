# Research: sources/llvm-project/llvm/test/MC/X86/apx/rol-encopt.s

Source group: `group-006963-c4429b6936b4`
Grouped report: `Docs/researches/groups/group-006963-c4429b6936b4_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/rol-encopt.s`
Canonicalization-focused `rol` file proving count `1` lowers to implicit-one encodings for both `{evex}` and `{nf}`, including APX explicit-destination cases. It is the shortest way to study how the assembler optimizes rotate counts.
