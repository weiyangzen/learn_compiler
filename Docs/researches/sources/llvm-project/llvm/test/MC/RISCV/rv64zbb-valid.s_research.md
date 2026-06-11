# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64zbb-valid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zbb-valid.s`
Positive RV64 `Zbb` coverage for `zext.h`, `rori`, `rev8`, `clzw`, `ctzw`, `cpopw`, `rolw`, `rorw`, and `roriw`, plus notable `li` lowering cases that exploit rotates. Integration-wise this checks both instruction encoding and optimizer-like constant materialization paths exposed by the assembler.
