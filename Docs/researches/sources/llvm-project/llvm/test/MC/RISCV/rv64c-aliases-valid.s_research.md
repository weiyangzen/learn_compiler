# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64c-aliases-valid.s

Source group: `group-006937-701c540c9987`
Grouped report: `Docs/researches/groups/group-006937-701c540c9987_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64c-aliases-valid.s`
Large alias-expansion suite for RV64 compressed integer/load-store forms, including multi-step `li` lowering to compressed ops where possible and zero-offset compressed `ld/sd` aliases. It is valuable for understanding how pseudo-lowering prefers compressed instructions under `+c`/`+zca`.
