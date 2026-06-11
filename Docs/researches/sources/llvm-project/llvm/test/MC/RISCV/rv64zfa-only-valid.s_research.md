# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64zfa-only-valid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zfa-only-valid.s`
Feature-isolation test for `Zfa`-only quad-register move instructions `fmvh.x.q` and `fmvp.q.x`, with a no-`Zfa` pass proving they are not implied by `+q,+zfh`. This is important extension-dependency documentation: presence of source/target FP formats is not enough without `Zfa`.
