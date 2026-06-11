# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64zhinxmin-invalid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zhinxmin-invalid.s`
Negative test for `Zhinxmin`, again emphasizing that FP register forms stay invalid and that `fcvt.d.h`/`fcvt.h.d` expect integer-register operands. Coverage is intentionally small and focused on register-class diagnostics.
