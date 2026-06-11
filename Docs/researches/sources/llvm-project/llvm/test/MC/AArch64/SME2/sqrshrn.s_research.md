# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/sqrshrn.s

Source group: `group-006722-4468824589fa`
Grouped report: `Docs/researches/groups/group-006722-4468824589fa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/sqrshrn.s`
Purpose: positive encoding/disassembly tests for `sqrshrn`.
Important symbols/configuration: exercises `.b <- {*.s-*}` and `.h <- {*.d-*}` 4-register-list forms with multiple immediates and standard round-trip checks.
Dependencies/integration: same MC stack as sibling shift tests.
Risks/study notes: good baseline for comparing opcode-bit differences against `sqrshrun` and `sqrshru`.
