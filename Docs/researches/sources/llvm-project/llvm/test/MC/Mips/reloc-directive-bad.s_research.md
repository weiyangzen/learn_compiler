# Research: sources/llvm-project/llvm/test/MC/Mips/reloc-directive-bad.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/reloc-directive-bad.s`
Parser/semantic negative test for `.reloc`. It checks two failure modes: a non-relocatable expression in the target (`.text+.text`) and using a numeric relocation code where a relocation name is required; this guards directive syntax and expression classification before object writing.
