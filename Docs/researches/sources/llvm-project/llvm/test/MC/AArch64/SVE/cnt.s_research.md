# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/cnt.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cnt.s`
Positive MC coverage for predicated vector `cnt` on `.b/.h/.s/.d`, plus MOVPRFX-compatible sequencing. This guards a unary predicated data-processing encoding family and ensures the disassembler retains the `cnt` mnemonic rather than collapsing to another alias.
