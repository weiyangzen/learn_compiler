# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/sqcvtu.s

Source group: `group-006722-4468824589fa`
Grouped report: `Docs/researches/groups/group-006722-4468824589fa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/sqcvtu.s`
Purpose: positive tests for `sqcvtu` encodings from signed wider inputs to unsigned narrower outputs.
Important symbols/configuration: covers pair-list and 4-register-list forms, `.h` from `.s`, `.b` from `.s`, and `.h` from `.d`; the standard LLVM MC/objdump/round-trip harness is reused.
Dependencies/integration: exercises SME2 opcode selection distinct from signed `sqcvt`/`sqcvtn`.
Risks/study notes: useful for studying opcode-field separation across signed/unsigned variants because operand shapes are mostly parallel.
