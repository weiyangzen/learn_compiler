# Research: sources/llvm-project/llvm/test/MC/RISCV/compress-rv32d.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/compress-rv32d.s`
Purpose: tests compressed double-precision load/store instructions for both `+c,+d` and `+zcd,+d`, on RV32 and RV64 where applicable. Important mnemonics are `fld/fsd` in stack-pointer and base-register forms, lowering to `c.fldsp`, `c.fsdsp`, `c.fld`, and `c.fsd`. Integration role: extension-gated compressed FP encoder/disassembler coverage. Risk/study note: it checks both legacy `c` umbrella behavior and standalone `zcd`.
