# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64zbkb-aliases-valid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zbkb-aliases-valid.s`
Alias normalization test for RV64 `Zbkb`, again mapping `ror`/`rorw` immediate forms to `rori`/`roriw`. It overlaps with `Zbb` behavior but is scoped to the crypto bit-manip subset.
