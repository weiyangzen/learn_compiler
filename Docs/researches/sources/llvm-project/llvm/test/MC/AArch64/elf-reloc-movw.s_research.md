# Research: sources/llvm-project/llvm/test/MC/AArch64/elf-reloc-movw.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/elf-reloc-movw.s`
Purpose: tests the full family of MOVW absolute relocations, signed and unsigned, across G0-G3 and addends. Key symbols are `#:abs_g0[_s]`, `#:abs_g1[_s]`, `#:abs_g2[_s]`, `#:abs_g3`, and arithmetic addends; integration is MOVZ/MOVK/MOVN relocation kind selection, with risk in signed-chunk extraction and addend folding.
