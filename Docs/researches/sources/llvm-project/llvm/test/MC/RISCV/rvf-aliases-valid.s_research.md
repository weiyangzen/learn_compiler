# Research: sources/llvm-project/llvm/test/MC/RISCV/rvf-aliases-valid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvf-aliases-valid.s`
Alias-rich `F` extension suite: memory pseudos, sign-injection aliases, compare aliases, CSR aliases (`frcsr/fscsr/frrm/fsrm/frflags/fsflags` and obsolete `frsr/fssr`), `fmv` spelling normalization, and omitted rounding modes. This file is important because it mixes true FP aliases with CSR-based pseudo-ops that only make sense when `F` or `Zfinx` is present.
