# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/ld.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/ld.s`
Purpose: positive encoding/disassembly coverage for `xvld` and indexed `xvldx`. Important symbols are the signed offset and cross-register-class base/index operands. Role: protects vector load addressing-mode parsing and printer aliases. Study note: symbol-with-modifier addressing is tested elsewhere; this file is immediate/register-form only.
