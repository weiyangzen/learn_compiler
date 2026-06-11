# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/splice.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/splice.s`
Positive encoding/disassembly test for `splice` across `.b/.h/.s/.d` element sizes using `{ zN, zN+1 }` lists and restricted predicates. It validates that parser, encoder, and decoder all preserve the special list syntax and feature gating; main risk is brittleness around pretty-print spacing and list formatting.
