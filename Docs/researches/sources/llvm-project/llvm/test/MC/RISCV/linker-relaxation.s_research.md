# Research: sources/llvm-project/llvm/test/MC/RISCV/linker-relaxation.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/linker-relaxation.s`
Relocation-emission matrix for `+relax` vs `-relax` on rv32/rv64. It covers `call`, `jal`, `%hi/%lo`, `%pcrel_hi/%pcrel_lo`, `%got_pcrel_hi`, `%tprel_hi`, `%tlsdesc_hi`, local vs external symbols, and a folded symbol-difference case that must not turn into a relocation; this is a core study file for how assembler relaxation changes emitted relocation sets.
