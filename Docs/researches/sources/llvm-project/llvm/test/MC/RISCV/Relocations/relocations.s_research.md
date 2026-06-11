# Research: sources/llvm-project/llvm/test/MC/RISCV/Relocations/relocations.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/Relocations/relocations.s`
Purpose: comprehensive relocation catalog for RISC-V instruction and data forms, including `%hi/%lo`, TLS, PC-relative, GOT, TLSDESC, branch/jump, and raw `.long/.quad`. Important symbols are `foo`, `.L0`-`.L5`, and `a_symbol`; important relocations include standard HI20/LO12 pairs, `TPREL_*`, `PCREL_*`, `GOT_HI20`, `TLS_GOT_HI20`, `TLS_GD_HI20`, `TLSDESC_*`, and `R_RISCV_JAL`. Integration role: canonical MC relocation mapping reference. Risk/study note: it distinguishes printer output from object relocation output and covers same-object GOT references explicitly to prevent over-folding.
