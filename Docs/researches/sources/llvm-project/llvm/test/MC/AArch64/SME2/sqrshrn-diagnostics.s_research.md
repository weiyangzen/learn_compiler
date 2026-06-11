# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/sqrshrn-diagnostics.s

Source group: `group-006722-4468824589fa`
Grouped report: `Docs/researches/groups/group-006722-4468824589fa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/sqrshrn-diagnostics.s`
Purpose: negative coverage for narrowing rounded shift-right `sqrshrn`.
Important symbols/configuration: checks invalid 5-register and misaligned 4-register lists, out-of-range `#65`, and invalid destination width `.s`.
Dependencies/integration: parser validation for immediate-narrowing op family.
Risks/study notes: narrower scope than `sqrshr-diagnostics.s`; failure coverage is concentrated on the most characteristic constraints.
