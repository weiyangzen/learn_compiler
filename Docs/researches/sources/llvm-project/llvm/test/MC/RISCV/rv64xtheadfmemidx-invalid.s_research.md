# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64xtheadfmemidx-invalid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64xtheadfmemidx-invalid.s`
Negative coverage for T-Head indexed floating-memory ops with `+d,+xtheadfmemidx` across both RV32 and RV64. It validates immediate range `[0,3]`, FP-vs-GPR operand classes, and disallows base/index addressing forms that do not match the custom syntax; main risk is that only a handful of malformed forms are sampled.
