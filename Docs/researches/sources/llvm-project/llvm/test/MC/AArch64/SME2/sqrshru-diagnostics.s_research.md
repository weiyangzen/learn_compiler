# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/sqrshru-diagnostics.s

Source group: `group-006722-4468824589fa`
Grouped report: `Docs/researches/groups/group-006722-4468824589fa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/sqrshru-diagnostics.s`
Purpose: negative coverage for unsigned rounded shift-right `sqrshru`.
Important symbols/configuration: checks list-shape errors, immediate range violations at both ends (`#65`, `#0`), and invalid destination width.
Dependencies/integration: parser-side width/immediate validation.
Risks/study notes: explicit `#0` rejection confirms immediates are strictly positive, not zero-based.
