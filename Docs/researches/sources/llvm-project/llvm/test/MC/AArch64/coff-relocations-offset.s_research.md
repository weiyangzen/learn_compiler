# Research: sources/llvm-project/llvm/test/MC/AArch64/coff-relocations-offset.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/coff-relocations-offset.s`
Purpose: checks COFF `adrp` pagebase relocations when symbol references need synthesized section-local labels at 1MB/2MB boundaries or offsets. Key symbols are `.Ltmp0/.Ltmp1/.Ltmp2` and generated `$L.rdata_1/$L.rdata_2`; integration is offset normalization into label symbols, with risk around page calculations and symbol creation thresholds.
