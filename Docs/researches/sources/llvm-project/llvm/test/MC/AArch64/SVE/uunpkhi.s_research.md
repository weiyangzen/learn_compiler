# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/uunpkhi.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uunpkhi.s`
Positive encoding/disassembly test for the widening unpack-high instruction. It is minimal but pins all legal widening stages and feature-disabled behavior; study how the high-half variant differs from `uunpklo` only by opcode bits.
