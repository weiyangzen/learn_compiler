# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/sqrshr-diagnostics.s

Source group: `group-006722-4468824589fa`
Grouped report: `Docs/researches/groups/group-006722-4468824589fa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/sqrshr-diagnostics.s`
Purpose: diagnostics for `sqrshr` immediate narrowing shifts.
Important symbols/configuration: checks vector-list shape errors, immediate range validation per source width (`[1,64]`, `[1,16]`, `[1,32]`), and invalid destination widths.
Dependencies/integration: validates width-dependent immediate rules in the parser.
Risks/study notes: immediate bounds encode semantic width knowledge, so this file is useful when tracing how asm parsing derives legal shift ranges.
