# Research: sources/llvm-project/llvm/test/Object/Mips/elf-mips64-rel.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/Object/Mips/elf-mips64-rel.yaml`
Purpose: round-trip test for complex MIPS64 RELA entries carrying primary/secondary/tertiary relocation types, addends, and a special symbol (`RSS_GP0`). Important config is the ELF64 MIPS header flags (`PIC`, `CPIC`, `NOREORDER`, `ARCH_64R2`), `.rela.text` entries like `R_MIPS_GPREL16/R_MIPS_SUB/R_MIPS_HI16`, GOT/CALL relocations, and the `.rodata`, `main`, and `printf` symbols. Risk/study note: multi-type MIPS relocations are one of the trickier ObjectYAML encodings, so this test is high value for both reader and writer fidelity.
