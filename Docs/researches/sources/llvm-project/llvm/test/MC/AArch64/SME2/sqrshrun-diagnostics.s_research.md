# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/sqrshrun-diagnostics.s

Source group: `group-006722-4468824589fa`
Grouped report: `Docs/researches/groups/group-006722-4468824589fa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/sqrshrun-diagnostics.s`
Purpose: negative parser coverage for signed-to-unsigned narrowing rounded shift-right `sqrshrun`.
Important symbols/configuration: validates bad list size/alignment, `#65` immediate rejection, and invalid destination width `.s`.
Dependencies/integration: diagnostic-only coverage.
Risks/study notes: this is the minimal failure companion to `sqrshrun.s`; no lower-bound immediate rejection is included here.
