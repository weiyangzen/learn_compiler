# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64zcb-valid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zcb-valid.s`
Compressed-bitmanip integration test proving `c.zext.w` is available only with the right extension mix: `+m,+zbb,+zba,+zcb`, and rejected on RV32. It also shows canonical compression of `add.uw s0, s0, zero`; the main dependency/risk is inter-extension coupling, which this file makes explicit.
