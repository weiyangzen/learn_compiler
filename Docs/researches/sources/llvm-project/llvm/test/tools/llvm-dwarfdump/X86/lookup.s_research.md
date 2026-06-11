# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/lookup.s

Source group: `group-006999-181a144dc947`
Grouped report: `Docs/researches/groups/group-006999-181a144dc947_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/lookup.s`
Purpose: tests `-lookup=<address>` by mapping PCs into the containing CU, subprogram, lexical block, and line table entries. Important symbols are `_foo`, lexical block range `[Ltmp0, Ltmp1)`, local `i`, and checks at addresses `0x4`, `0xb`, and `0x14`. Dependencies are Darwin debug info plus line info and Apple accelerator/type sections. Integration role is address-based lookup and source-location reporting coverage. Risk: output depends on exact line-table generation and block boundaries.
