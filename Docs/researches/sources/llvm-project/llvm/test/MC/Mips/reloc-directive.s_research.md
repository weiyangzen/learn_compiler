# Research: sources/llvm-project/llvm/test/MC/Mips/reloc-directive.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/reloc-directive.s`
Broad positive test for MIPS `.reloc` directive support across many relocation names, BFD aliases, and ABIs. It validates both printed assembly form and emitted section/relocation contents, especially addend handling differences between REL-style O32 and explicit-addend N32/N64; the main risk is that adding a relocation kind can break serialization, ordering, or symbol/addend formatting for one ABI only.
