# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/sqdmulh.s

Source group: `group-006722-4468824589fa`
Grouped report: `Docs/researches/groups/group-006722-4468824589fa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/sqdmulh.s`
Purpose: comprehensive positive matrix of `sqdmulh` encodings.
Important symbols/configuration: covers 2-register and 4-register groups, element widths `.b/.h/.s/.d`, both scalar-vector third operand and grouped third operand, plus canonical rendering of explicit lists and ranges.
Dependencies/integration: stresses encoder/decoder tables, tuple parsing, and instruction-printer normalization across many operand permutations.
Risks/study notes: this is effectively a coverage grid; good study file for operand encoding regularity, but brittle to any mnemonic-formatting change.
