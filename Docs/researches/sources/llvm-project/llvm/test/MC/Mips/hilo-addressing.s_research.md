# Research: sources/llvm-project/llvm/test/MC/Mips/hilo-addressing.s

Source group: `group-006920-212276cf27df`
Grouped report: `Docs/researches/groups/group-006920-212276cf27df_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/hilo-addressing.s`
Tests `%hi/%lo` semantics for constants and label differences. It verifies carry from low 16 bits into `%hi` for `0xdeadbeef`, constant-folded `%hi($L3-$L1)`/`%lo(...)` without relocations, and an error under `ERR` when the expression is not relocatable (`und-$L3`). Integration role is classic HI16/LO16 fixup policy and local-expression folding.
