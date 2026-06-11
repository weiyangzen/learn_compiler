# Research: sources/llvm-project/llvm/test/MC/RISCV/rvd-valid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvd-valid.s`
Broad valid `D` extension suite across RV32/RV64, including loads/stores, fused ops, arithmetic, sign/min/max, conversions, compares, classifications, and rounding modes. Important dependency note: the file explicitly checks that `D` implies `F`; it is one of the primary floating-point encoder baselines.
