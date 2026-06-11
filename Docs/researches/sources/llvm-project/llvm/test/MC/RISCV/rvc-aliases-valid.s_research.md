# Research: sources/llvm-project/llvm/test/MC/RISCV/rvc-aliases-valid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvc-aliases-valid.s`
Compressed-alias normalization test for loads/stores written as `(reg)` with omitted zero offset. It verifies canonical printed forms like `c.lw s0, 0(s1)` and `c.swsp s0, 0(sp)` on both RV32 and RV64.
