# Research: sources/llvm-project/llvm/test/MC/LoongArch/Relocations/relax-align-in-subsection.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Relocations/relax-align-in-subsection.s`
Purpose: tests conservative `R_LARCH_ALIGN` emission across subsections when a later higher-order relaxable instruction can affect layout ordering. Important symbols are `.text` vs `.text 1`, optional `FILL`, and a `norelax` block that still becomes effectively relax-sensitive. Role: protects cross-subsection ordering logic in alignment relocation emission. Risk/study note: the comment explains the subtle ordering argument better than the code alone.
