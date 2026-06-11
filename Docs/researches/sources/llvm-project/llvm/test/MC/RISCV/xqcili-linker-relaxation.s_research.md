# Research: sources/llvm-project/llvm/test/MC/RISCV/xqcili-linker-relaxation.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqcili-linker-relaxation.s`
Linker-relaxation relocation test for symbol-bearing `qc.e.li` and `qc.li`. It checks that `qc.e.li a0, sym` emits vendor `R_RISCV_QC_E_32` and `qc.li a0, %qc.abs20(sym)` emits `R_RISCV_QC_ABS20_U`, both with `R_RISCV_RELAX` under `+relax`, and both placed in branch-over-relaxable contexts. Integration role is ABI/relaxation contract coverage. Risk: relocation names are vendor-specific and easy to regress if custom relocation plumbing changes. Study note: this is the load-immediate analogue of the long-branch relaxation tests.
