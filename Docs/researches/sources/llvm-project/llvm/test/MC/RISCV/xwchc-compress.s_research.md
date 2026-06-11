# Research: sources/llvm-project/llvm/test/MC/RISCV/xwchc-compress.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xwchc-compress.s`
Compression-behavior test for the `xwchc` extension using standard load/store spellings. It shows when ordinary `lbu`/`sb`/`lhu`/`sh` memory ops on base or `sp` addresses compress into `qk.c.*` forms, and when they remain normal 32-bit instructions due to offset/base constraints. Integration role is instruction-compression pattern coverage from the generic mnemonic side. Risk: this depends on assembler compression preferences, not just encoding legality. Study note: the file is especially useful for discovering the immediate windows of each compressed form without reading raw encodings.
