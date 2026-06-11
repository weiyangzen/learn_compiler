# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/st1w.s

Source group: `group-006722-4468824589fa`
Grouped report: `Docs/researches/groups/group-006722-4468824589fa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/st1w.s`
Purpose: positive tests for word `st1w`.
Important symbols/configuration: mirrors sibling store tests with `lsl #2` in register-offset addressing and matching VL-scaled immediate forms.
Dependencies/integration: same SME2 memory-instruction path as `st1b/h/d`.
Risks/study notes: these four `st1*` files together form a width-scaling test family; cross-file consistency matters more than any single case.
