# Research: sources/llvm-project/llvm/test/MC/RISCV/rvzhinx-valid.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvzhinx-valid.s`
Purpose: encoding/disassembly regression for `+zhinx`. Important symbols/config: fused/basic half arithmetic, `fsqrt`, sign/min/max, compares/classify, integer<->half conversions, and rounding-mode variants, all using GPR operands. Dependencies/integration: confirms MC support for HINX encoding/printer paths on RV32/RV64; risk/study note: complementary to `rvzfh-valid.s`, but without FP register-file or half memory instructions.
