# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/andv-diagnostics.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/andv-diagnostics.s`
Negative diagnostics for `andv`, covering destination element-width legality, invalid vector destinations, predicate-range enforcement, and movprfx hazards. Study note: this file clarifies that reduction result register width must match the vector element type exactly.
