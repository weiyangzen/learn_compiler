# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/xsfmm-invalid.s

Source group: `group-006939-3b571b0d8e4b`
Grouped report: `Docs/researches/groups/group-006939-3b571b0d8e4b_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/xsfmm-invalid.s`
Purpose: negative tests for the nonstandard `xsfmm*` extension family, validating operand parsing for `sf.vsettnt` and several `sf.mm.*` matrix-multiply-like forms. Important configuration enables multiple `xsfmm` feature flags on both RV32 and RV64 and checks exact line/column diagnostics. Integration role: this file protects parser constraints for extension-specific syntax not covered by standard RVV tests. Study note: visible constraints show accepted `sf.vsettnt` element-width set differs from standard `vsetvl` syntax and includes `w[1|2|4]` instead of LMUL.
