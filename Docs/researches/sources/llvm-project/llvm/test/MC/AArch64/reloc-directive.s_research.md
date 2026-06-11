# Research: sources/llvm-project/llvm/test/MC/AArch64/reloc-directive.s

Source group: `group-006754-1bb56b82b8cf`
Grouped report: `Docs/researches/groups/group-006754-1bb56b82b8cf_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/reloc-directive.s`
Purpose: coverage test for valid `.reloc` forms on AArch64, including symbol, section, addend, named relocation, and BFD aliases.
Important symbols/configuration: uses `.text` and `.data`, symbol `foo`, relocation names `R_AARCH64_NONE/ABS64/TLSDESC/IRELATIVE` and `BFD_RELOC_*`.
Dependencies/integration: verifies assembly printing and actual ELF relocation records via `llvm-readobj -r`.
Risks/study notes: useful map between GNU/BFD spellings and final AArch64 relocation kinds.
