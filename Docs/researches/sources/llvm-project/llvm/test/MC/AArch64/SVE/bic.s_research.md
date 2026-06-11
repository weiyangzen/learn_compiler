# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/bic.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/bic.s`
Positive encoding and alias coverage for `bic`, including logical-immediate cases that canonicalize to `and` with inverted masks, vector-vector and predicated forms, predicate-result forms, and alias printing for same-register widths. Study note: this file is a good reference for how assembler mnemonics and disassembler canonical mnemonics intentionally differ.
