# Research: sources/llvm-project/llvm/test/MC/LoongArch/Basic/Integer/invalid.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Integer/invalid.s`
Large negative test for shared LoongArch integer diagnostics: out-of-range immediates, invalid mnemonics/registers, wrong operand counts/types, feature gating, and bitfield `msb < lsb`. It depends heavily on exact parser diagnostics and integrates as the primary assembler validation suite for the base integer ISA. Risk is line-number/message brittleness; study by the comment-grouped immediate classes and constraint categories.
