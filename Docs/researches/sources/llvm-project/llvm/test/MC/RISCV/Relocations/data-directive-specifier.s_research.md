# Research: sources/llvm-project/llvm/test/MC/RISCV/Relocations/data-directive-specifier.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/Relocations/data-directive-specifier.s`
Purpose: tests `%pltpcrel` and `%gotpcrel` in `.word` directives, relocation emission, addends, sign extension across RV32/RV64, and misuse diagnostics. Important symbols are `g`, `l`, `extern`, and `data1`; relocations are `R_RISCV_PLT32` and `R_RISCV_GOT32_PCREL`. Integration role: data-directive counterpart to instruction-level pcrel modifiers. Risk/study note: restrictions are strict: only `.word`, and only relocatable expressions, which the `ERR` block documents.
