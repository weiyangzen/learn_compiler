# Research: sources/llvm-project/llvm/test/MC/COFF/label-undefined.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/label-undefined.s`
Purpose: verifies assembler labels beginning with `L` cannot remain undefined in COFF expressions. Important instructions are `movl Lundefined, %eax` and `movl Lundefined2, %eax`; integration is symbol classification/undefined-symbol diagnostics, with risk around treating temporary labels like externals.
