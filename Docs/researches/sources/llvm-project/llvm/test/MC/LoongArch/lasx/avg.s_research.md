# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/avg.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/avg.s`
Purpose: positive coverage for `xvavg.*` and `xvavg.*u` across byte/half/word/dword lanes. Important symbols are the signed vs unsigned suffixes and per-width encodings. Role: protects arithmetic-average opcode mapping. Risk/study note: the semantic distinction between signed and unsigned variants is represented only through mnemonic/encoding selection.
