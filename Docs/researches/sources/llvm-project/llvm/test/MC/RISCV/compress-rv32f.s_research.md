# Research: sources/llvm-project/llvm/test/MC/RISCV/compress-rv32f.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/compress-rv32f.s`
Purpose: tests RV32-only compressed single-precision load/store instructions for `+c,+f` and `+zcf,+f`. Important mnemonics are `flw/fsw` in SP-relative and base-relative forms, becoming `c.flwsp`, `c.fswsp`, `c.flw`, and `c.fsw`. Integration role: compressed FP32 encoding coverage and extension gating. Risk/study note: the file explicitly targets RV32-only forms, distinguishing it from the double-precision file.
