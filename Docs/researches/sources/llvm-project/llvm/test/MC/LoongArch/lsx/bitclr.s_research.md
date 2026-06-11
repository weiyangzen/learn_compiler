# Research: sources/llvm-project/llvm/test/MC/LoongArch/lsx/bitclr.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/bitclr.s`
Purpose: verifies LSX bit-clear register and immediate forms `vbitclr.*` / `vbitclri.*`. Role: protects width-sensitive immediate encoding and opcode mapping for this LSX bit-manipulation family. Study note: like the LASX counterpart, it is a surface test complemented by shared invalid-immediate diagnostics elsewhere in the directory.
