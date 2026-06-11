# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64zfh-invalid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zfh-invalid.s`
Negative test for half-precision `Zfh` on RV64. It covers load/store simm12 bounds and integer-vs-FP register mismatches on `fcvt.l.h`, `fcvt.lu.h`, `fcvt.h.l`, `fcvt.h.lu`; this is mainly operand validation and address-range enforcement.
