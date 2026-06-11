# Research: sources/llvm-project/llvm/test/MC/ELF/undef.s

Source group: `group-006914-abe8b983eb1b`
Grouped report: `Docs/researches/groups/group-006914-abe8b983eb1b_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/undef.s`
Purpose: documents which undefined and local symbols appear in the ELF symbol table, including hidden undefineds and local section symbols referenced from `.rodata`. Important symbols are `.Lsym8`, `sym6`, `hidden`, `undef`; risk is over-emitting private temporaries or mis-typing undefined objects.
