# Research: sources/llvm-project/llvm/test/MC/RISCV/rvzdinx-aliases-valid.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvzdinx-aliases-valid.s`
Purpose: checks `+zdinx` assembler/disassembler alias handling for double-precision-in-integer-register form. Important config/symbols: `-M no-aliases` vs default printing, `fmv/fabs/fneg`, `fgt/fge` canonicalizing to `flt/fle`, and omitted rounding-mode aliases defaulting to `dyn` for fused/basic FP ops. Dependencies/integration: exercises `llvm-mc`, `llvm-objdump`, and RISC-V alias tables on both RV32/RV64; risk/study note: only valid alias paths are covered here, not rejection cases.
