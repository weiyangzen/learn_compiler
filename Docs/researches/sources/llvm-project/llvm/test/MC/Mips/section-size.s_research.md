# Research: sources/llvm-project/llvm/test/MC/Mips/section-size.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/section-size.s`
Tests `-mips-round-section-sizes` behavior by creating sections with varying alignment and contents, then checking final ELF section size and alignment. Important distinction is among executable (`"ax"`), alloc-only (`"a"`), and no-flags sections, including an extreme `.p2align 16`; the study point is that section size rounding is target policy, not just generic ELF padding.
