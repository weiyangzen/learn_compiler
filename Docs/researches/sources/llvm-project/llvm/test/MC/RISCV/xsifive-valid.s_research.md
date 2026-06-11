# Research: sources/llvm-project/llvm/test/MC/RISCV/xsifive-valid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xsifive-valid.s`
Positive encode/decode test for SiFive `sf.cflush.d.l1`, `sf.cdiscard.d.l1`, and `sf.cease` on RV32 and RV64. It covers both explicit `x0` and implicit no-operand alias forms for the cache ops, plus a nonzero register example, showing assembler canonicalization to `zero` where applicable. Integration role is custom-op aliasing and encoding coverage. Risk: no invalid register-class subtleties beyond presence/absence are tested. Study note: the no-operand spellings are true aliases for the `x0` forms.
