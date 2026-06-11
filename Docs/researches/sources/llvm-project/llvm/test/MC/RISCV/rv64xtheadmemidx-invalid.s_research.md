# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64xtheadmemidx-invalid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64xtheadmemidx-invalid.s`
Negative test for T-Head indexed integer memory instructions, covering bad destination/source addressing forms and immediate bounds for displacement and submode fields. Integration role is parser validation for two custom syntaxes: post-indexed `(a1), imm, mode` and register-indexed `a1, a2, mode`; study note: many diagnostics are form-specific, so this file is important for front-end usability.
