# Research: sources/llvm-project/llvm/test/MC/Mips/sc-expansion.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/sc-expansion.s`
Tests how `sc` expands across ISA/ABI combinations, especially for MIPS32/64 R6 where out-of-range offsets must be legalized into address materialization plus `sc 0($tmp)`. Important configuration is the split among classic encodings, `addiu`/`daddiu` helpers, and full constant synthesis for large displacements or symbols; this is a pseudo-expansion correctness test with relocation expectations embedded in objdump output.
