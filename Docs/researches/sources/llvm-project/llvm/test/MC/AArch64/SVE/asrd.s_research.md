# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/asrd.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/asrd.s`
Positive encoding test for predicated-immediate `asrd` across all widths, with movprfx compatibility cases appended. Important symbols are the width-specific opcodes and the exact max-immediate examples, which ensure boundary encodings are preserved.
