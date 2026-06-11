# Research: sources/llvm-project/llvm/test/MC/RISCV/cfi-advance.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/cfi-advance.s`
Purpose: tests `.cfi_*` location-advance encoding and relaxation-aware relocation rewriting in `.eh_frame`. Important symbols are `test`, `.L0`, and a separate `.text1` section calling `.L0`; with `+relax`, extra local symbols and `ADD/SUB/SET` relocations appear in `.rela.eh_frame`. Integration role: DWARF frame generation under linker relaxation, plus symbol-table side effects. Risk/study note: this is a subtle interaction between debug info addresses and relaxable layout, not register mapping.
