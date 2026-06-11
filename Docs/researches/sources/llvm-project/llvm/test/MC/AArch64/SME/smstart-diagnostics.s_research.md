# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/smstart-diagnostics.s

Source group: `group-006713-61ce7368080c`
Grouped report: `Docs/researches/groups/group-006713-61ce7368080c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/smstart-diagnostics.s`
- Purpose: negative test for `smstart` operand spelling.
- Important symbols/config: only legal keywords are implied by the positive file (`sm`, `za`, or omitted); arbitrary tokens fail.
- Dependencies/integration: parser diagnostic check.
- Risks/study notes: minimal coverage, mainly guarding keyword matching.
