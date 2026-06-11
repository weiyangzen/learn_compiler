# Research: sources/llvm-project/llvm/test/MC/ARM/neon-dup-encoding.s

Source group: `group-006907-a657d6f9b833`
Grouped report: `Docs/researches/groups/group-006907-a657d6f9b833_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/neon-dup-encoding.s`
Purpose: encodes NEON `vdup` from a core register or from a lane of a `d` register, across `d/q` destinations and 8/16/32-bit element widths. Dependencies/integration: this is a compact reference file for scalar/broadcast operand forms, with low semantic complexity and good study value for lane-source encoding patterns.
