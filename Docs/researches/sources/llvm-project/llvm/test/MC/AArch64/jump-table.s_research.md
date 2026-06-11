# Research: sources/llvm-project/llvm/test/MC/AArch64/jump-table.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/jump-table.s`
Purpose: verifies relocations generated for a typical compiler-emitted jump table. Key symbols are `.LJTI0_0` in `.rodata`, `adrp/add` to materialize its address, and `.xword` table entries pointing back into `.text`; integration is page/lo12 relocations plus ABS64 table-entry relocations.
