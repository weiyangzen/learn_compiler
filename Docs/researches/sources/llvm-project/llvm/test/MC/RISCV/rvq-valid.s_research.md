# Research: sources/llvm-project/llvm/test/MC/RISCV/rvq-valid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvq-valid.s`
Broad valid `Q` extension baseline across RV32/RV64, including quad loads/stores, fused ops, arithmetic, sign/min/max, conversions to/from `S`/`D`/integers, compare/classify, and rounding modes. It explicitly notes that `Q` implies `D` and `F`, so it also checks inherited instruction availability.
