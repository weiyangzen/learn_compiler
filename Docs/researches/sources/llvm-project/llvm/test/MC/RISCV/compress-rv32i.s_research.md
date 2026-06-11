# Research: sources/llvm-project/llvm/test/MC/RISCV/compress-rv32i.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/compress-rv32i.s`
Purpose: large canonical compression test for core integer/branch/control-flow instructions on RV32 and RV64 with `+c`. Important coverage includes aliases (`mv`, `nop`, `ret`, `ebreak`), stack-pointer special cases (`c.addi16sp`, `c.lwsp`, `c.swsp`), arithmetic/logical compressed forms, and compressed branch/jump encodings. Integration role: primary compressed integer instruction selection/disassembly reference. Risk/study note: many checks depend on alias-vs-no-alias printing, so changes in pretty-printer policy can affect it even when encodings stay correct.
