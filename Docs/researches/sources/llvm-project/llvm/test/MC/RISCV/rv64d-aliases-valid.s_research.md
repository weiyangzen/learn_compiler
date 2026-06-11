# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64d-aliases-valid.s

Source group: `group-006937-701c540c9987`
Grouped report: `Docs/researches/groups/group-006937-701c540c9987_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64d-aliases-valid.s`
Alias test for RV64D conversions that omit explicit rounding mode, verifying they canonicalize to `dyn`. It is concise but important because these optional-RM forms are common assembler sugar.
