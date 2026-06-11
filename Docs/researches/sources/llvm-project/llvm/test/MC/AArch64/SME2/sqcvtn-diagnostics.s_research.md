# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/sqcvtn-diagnostics.s

Source group: `group-006722-4468824589fa`
Grouped report: `Docs/researches/groups/group-006722-4468824589fa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/sqcvtn-diagnostics.s`
Purpose: negative tests for `sqcvtn` operand validation.
Important symbols/configuration: checks two error classes: bad vector-list cardinality/alignment and invalid destination/source width combinations.
Dependencies/integration: validates exact diagnostic text from the AArch64 asm parser under `-mattr=+sme2`.
Risks/study notes: messages are string-fragile; note the parser distinguishes `invalid number of vectors` from the more specific “expected list with 4 consecutive SVE vectors...”.
