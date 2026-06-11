# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64zaamo-invalid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zaamo-invalid.s`
Invalid test for RV64 atomic memory ops in the `A`/`Zaamo` space. It checks the custom memory-operand parser (`(rs1)` only, zero offset only) and rejects illegal suffix spellings beyond `.aq`, `.rl`, `.aqrl`; this is mostly parser robustness rather than encoder coverage.
