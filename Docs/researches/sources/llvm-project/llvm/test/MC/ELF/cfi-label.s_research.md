# Research: sources/llvm-project/llvm/test/MC/ELF/cfi-label.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/cfi-label.s`
Tests `.cfi_label` symbol creation inside `.eh_frame`, symbol visibility (`local`, `global`), ordering in the CFI stream, and several misuse diagnostics. Integration-wise it spans assembler symbol table handling plus DWARF frame instruction stream labeling; the main risk is duplicate-symbol and scope handling.
