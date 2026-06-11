# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/srshl-diagnostics.s

Source group: `group-006722-4468824589fa`
Grouped report: `Docs/researches/groups/group-006722-4468824589fa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/srshl-diagnostics.s`
Purpose: diagnostics for grouped `srshl`.
Important symbols/configuration: covers invalid list sizes/alignment for 2- and 4-register groups, restricted scalar register range, and suffix mismatches.
Dependencies/integration: parser validation for tied grouped binary ops with scalar or grouped shift operands.
Risks/study notes: unlike `sqdmulh-diagnostics.s`, this file does not test destination/source list mismatch, implying `srshl` may not require the same tied-operand rule exposure here.
