# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/sign-injection.s

Source group: `group-006939-3b571b0d8e4b`
Grouped report: `Docs/researches/groups/group-006939-3b571b0d8e4b_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/sign-injection.s`
Purpose: tests FP sign-injection families `vfsgnj`, `vfsgnjn`, and `vfsgnjx` in vector/vector and vector/scalar-FP forms under `+v +f`. Integration role: validates a core FP data-manipulation family that also underlies aliases like `vfneg.v` and `vfabs.v` tested elsewhere. Study note: pairing this file with `aliases.s` shows how canonical sign-injection instructions back user-friendly negate/abs pseudos.
