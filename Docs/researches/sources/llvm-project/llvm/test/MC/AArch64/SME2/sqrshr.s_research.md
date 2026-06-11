# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/sqrshr.s

Source group: `group-006722-4468824589fa`
Grouped report: `Docs/researches/groups/group-006722-4468824589fa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/sqrshr.s`
Purpose: positive coverage for `sqrshr` encodings with explicit immediates.
Important symbols/configuration: tests pair-list `.h <- {*.s-*}` and 4-register-list `.b/.h` forms, using `llvm-objdump --no-print-imm-hex` so checks match decimal immediates.
Dependencies/integration: assembler/disassembler plus immediate pretty-printing.
Risks/study notes: unlike simple opcode tests, this also locks the decoded immediate text; compare against `sqrshrn`/`sqrshru`/`sqrshrun` for family differences.
