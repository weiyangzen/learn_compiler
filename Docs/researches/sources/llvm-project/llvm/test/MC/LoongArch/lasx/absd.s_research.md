# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/absd.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/absd.s`
Purpose: positive encoding/disassembly regression for LASX absolute-difference instructions `xvabsd.*` in signed and unsigned forms. Key checks are `CHECK-ENCODING` byte sequences and `CHECK-INST` round-tripped mnemonics. Dependencies: `llvm-mc`, `llvm-objdump`, FileCheck. Role: guards LASX opcode-table, operand decoding, and printer stability; risk/study note: positive examples only, with range checking deferred to invalid-immediate coverage.
