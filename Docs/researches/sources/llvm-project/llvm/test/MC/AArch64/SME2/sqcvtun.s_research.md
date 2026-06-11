# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/sqcvtun.s

Source group: `group-006722-4468824589fa`
Grouped report: `Docs/researches/groups/group-006722-4468824589fa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/sqcvtun.s`
Purpose: positive encoding/disassembly coverage for signed-to-unsigned narrowing with `sqcvtun`.
Important symbols/configuration: tests `.b <- {*.s-*}` and `.h <- {*.d-*}` 4-register-list forms and standard feature-gate behavior.
Dependencies/integration: assembler/disassembler coverage parallels `sqcvtn` but with different opcode bits.
Risks/study notes: alias/canonical formatting is normalized to spaced register ranges in `CHECK-INST`.
