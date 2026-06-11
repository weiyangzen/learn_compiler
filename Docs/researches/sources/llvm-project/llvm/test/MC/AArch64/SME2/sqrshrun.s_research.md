# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/sqrshrun.s

Source group: `group-006722-4468824589fa`
Grouped report: `Docs/researches/groups/group-006722-4468824589fa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/sqrshrun.s`
Purpose: positive encodings for `sqrshrun`.
Important symbols/configuration: tests `.b <- {*.s-*}` and `.h <- {*.d-*}` 4-register lists, decimal immediates, and standard MC round-trip harness.
Dependencies/integration: assembler, decoder, and pretty-printer coverage.
Risks/study notes: compare low-byte encodings with `sqrshrn.s` to see unsigned-result opcode differentiation.
