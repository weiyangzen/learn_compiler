# Research: sources/llvm-project/llvm/test/MC/RISCV/xqcilsm-valid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqcilsm-valid.s`
Positive encode/decode coverage for `xqcilsm` instructions with representative aligned offsets and count immediates. It proves the main six mnemonics assemble and disassemble correctly. Integration role is baseline MC backend coverage for the extension. Risk: no alias/compression behavior beyond zero-offset shorthand is covered here. Study note: all tested offsets are 4-byte granular, matching the invalid file’s constraints.
