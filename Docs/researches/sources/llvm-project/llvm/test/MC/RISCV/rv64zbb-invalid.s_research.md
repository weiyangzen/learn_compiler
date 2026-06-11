# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64zbb-invalid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zbb-invalid.s`
Negative coverage for RV64 `Zbb` word ops, checking operand count on `clzw/ctzw/cpopw/rolw/rorw/roriw` and immediate bounds for `roriw` `[0,31]` and `rori` `[0,63]`. It guards both unary/binary arity and RV64-specific rotate-immediate limits.
