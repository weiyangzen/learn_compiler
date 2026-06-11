# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/str-diagnostics.s

Source group: `group-006722-4468824589fa`
Grouped report: `Docs/researches/groups/group-006722-4468824589fa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/str-diagnostics.s`
Purpose: single negative test for SME2 table-store syntax.
Important symbols/configuration: verifies that `str zt, [x0]` is rejected with “expected zt0”.
Dependencies/integration: parser diagnostic coverage for the special `zt0` lookup-table register name.
Risks/study notes: small but important because `zt0` naming is exceptional versus normal register classes.
