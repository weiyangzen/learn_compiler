# Research: sources/llvm-project/llvm/test/MC/RISCV/priv-rv64-invalid.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/priv-rv64-invalid.s`
rv64-only extension of the invalid privileged memory-operand checks. It covers `hlv.wu`, `hlv.d`, and `hsv.d`, verifying the same “parenthesized base with optional zero offset only” contract applies to RV64 variants.
