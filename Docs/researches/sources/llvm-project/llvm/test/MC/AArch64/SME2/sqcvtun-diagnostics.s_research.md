# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/sqcvtun-diagnostics.s

Source group: `group-006722-4468824589fa`
Grouped report: `Docs/researches/groups/group-006722-4468824589fa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/sqcvtun-diagnostics.s`
Purpose: diagnostics coverage for `sqcvtun`.
Important symbols/configuration: rejects oversized register lists, misaligned 4-register lists, and unsupported `.h <- {*.s-*}` shape.
Dependencies/integration: parser-side SME2 validation only.
Risks/study notes: one diagnostic says “matching element types” while sibling files sometimes use singular “type”; these tests lock in current wording.
