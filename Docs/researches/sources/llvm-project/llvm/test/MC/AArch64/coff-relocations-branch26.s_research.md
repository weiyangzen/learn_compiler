# Research: sources/llvm-project/llvm/test/MC/AArch64/coff-relocations-branch26.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/coff-relocations-branch26.s`
Purpose: tests `IMAGE_REL_ARM64_BRANCH26` relocations for branches to private labels in same and different sections, plus rejection of non-zero symbol offsets. Key COFF symbols are `.def`, `.scl 3`, `.type 32`, and private labels `.Ltarget`/`.Lother_target`; integration is Windows symbol table + branch fixup lowering, with risk around local-label treatment across sections.
