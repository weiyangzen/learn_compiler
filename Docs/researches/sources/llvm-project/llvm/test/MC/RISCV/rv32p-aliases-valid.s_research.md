# Research: sources/llvm-project/llvm/test/MC/RISCV/rv32p-aliases-valid.s

Source group: `group-006937-701c540c9987`
Grouped report: `Docs/researches/groups/group-006937-701c540c9987_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv32p-aliases-valid.s`
Alias-expansion coverage for the experimental packed-SIMD `P` extension on RV32, including move/neg/abs/compare-zero and RV32-only pair/scalar aliases. It mainly verifies alias-to-canonical normalization across assembly and objdump; risk is churn because `experimental-p` semantics and spellings are less stable.
