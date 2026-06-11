# Research: sources/llvm-project/llvm/test/MC/Sparc/sparc-natural-instructions.s

Source group: `group-006943-74769fb4e9bb`
Grouped report: `Docs/researches/groups/group-006943-74769fb4e9bb_research.md`

## `sources/llvm-project/llvm/test/MC/Sparc/sparc-natural-instructions.s`
Purpose: Solaris “natural” instruction aliases that change meaning with target width. `.nword`, `ldn/stn/ldna/stna/casn`, `slln/srln/sran`, `clrn`, and `%ncc` all select 32-bit or 64-bit forms depending on target; integration role is width-polymorphic mnemonic expansion, with obvious regression risk because the same source intentionally assembles differently on SPARC32 vs SPARC64.
