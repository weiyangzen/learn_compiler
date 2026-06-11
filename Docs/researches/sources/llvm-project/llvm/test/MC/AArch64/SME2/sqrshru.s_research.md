# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/sqrshru.s

Source group: `group-006722-4468824589fa`
Grouped report: `Docs/researches/groups/group-006722-4468824589fa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/sqrshru.s`
Purpose: positive tests for `sqrshru` encodings.
Important symbols/configuration: covers pair-list and 4-register-list source groups, decimal immediate printing, feature gating, and fallback unknown disassembly without SME2.
Dependencies/integration: same round-trip path as other MC tests, but for unsigned result semantics.
Risks/study notes: the instruction printer preserves grouped-list style (`{ z0.s - z3.s }`) rather than expanding every list.
