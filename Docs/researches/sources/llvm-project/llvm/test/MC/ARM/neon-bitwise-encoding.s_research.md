# Research: sources/llvm-project/llvm/test/MC/ARM/neon-bitwise-encoding.s

Source group: `group-006907-a657d6f9b833`
Grouped report: `Docs/researches/groups/group-006907-a657d6f9b833_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/neon-bitwise-encoding.s`
Purpose: very broad NEON bitwise/compare alias regression covering `vand/veor/vorr/vbic/vorn/vmvn/vbsl/vbit/vbif`, immediate forms, optional type suffix normalization, two-operand aliases, and compare aliases like `vclt/vcle/vaclt/vacle`. Dependencies/integration: it is a parser-normalization heavy file, not just an encoding file, because many distinct spellings collapse to identical encodings or reverse operands under alias rules; main risks are preserving suffix-insensitive behavior and alias reversal semantics.
