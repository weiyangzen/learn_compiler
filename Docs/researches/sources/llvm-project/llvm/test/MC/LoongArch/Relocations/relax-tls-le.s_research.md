# Research: sources/llvm-project/llvm/test/MC/LoongArch/Relocations/relax-tls-le.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Relocations/relax-tls-le.s`
Purpose: checks relaxation tagging for TLS local-exec relocation modifiers `%le_hi20_r`, `%le_add_r`, and `%le_lo12_r` on LA32 and LA64. Important distinction: the base relocation kind is unchanged, but `R_LARCH_RELAX` is added only under `+relax`. Role: protects ABI contracts for TLS-LE relaxed forms. Study note: the only ISA difference is `add.w`/`addi.w` vs `add.d`/`addi.d`.
