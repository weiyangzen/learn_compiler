# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64q-valid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64q-valid.s`
Valid encoding/round-trip test for RV64-only `Q` conversion instructions `fcvt.l.q`, `fcvt.lu.q`, `fcvt.q.l`, `fcvt.q.lu`, including explicit and implicit rounding modes. It also asserts RV32 rejection under `+q`, so it ties feature enablement to `RV64I`; risk is limited breadth, since only conversion ops appear.
