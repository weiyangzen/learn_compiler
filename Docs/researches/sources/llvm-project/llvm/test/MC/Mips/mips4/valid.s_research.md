# Research: sources/llvm-project/llvm/test/MC/Mips/mips4/valid.s

Source group: `group-006926-089ece8e74c7`
Grouped report: `Docs/researches/groups/group-006926-089ece8e74c7_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips4/valid.s`
Large positive golden file for `mips4` on a `mips64` target, covering classic MIPS IV plus 64-bit integer, memory, FP convert/round/trunc, indexed FP memory, and four-operand FP fused ops. It checks aliases, canonical printer output, many exact encodings, `%hi/%lo` relocation syntax, and selected `MCInst` names, so it spans parser, encoder, and printer layers. Like the other big valid files, the main risks are monolithic maintenance cost and mixed concern boundaries.
