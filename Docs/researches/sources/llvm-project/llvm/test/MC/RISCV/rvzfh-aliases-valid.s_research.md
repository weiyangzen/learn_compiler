# Research: sources/llvm-project/llvm/test/MC/RISCV/rvzfh-aliases-valid.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvzfh-aliases-valid.s`
Purpose: verifies alias lowering/printing for full `+zfh` half-precision instructions. Important symbols/config: pseudo aliases `fmv/fabs/fneg`, compare aliases `fgt/fge`, `flh/fsh`, and omitted-rounding aliases for arithmetic, sqrt, and `fcvt` both to and from integer. Dependencies/integration: covers assembler/disassembler alias tables on RV32/RV64 and objdump round-trips; risk/study note: broad alias coverage, but no invalid inputs.
