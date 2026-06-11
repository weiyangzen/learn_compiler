# Research: sources/llvm-project/llvm/test/MC/RISCV/rvi-pseudos-invalid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvi-pseudos-invalid.s`
Negative test for pseudo-instruction front-end rules, especially `lga` requiring a bare symbol and store-pseudo operand form validation with `%lo/%hi`. It is useful because these failures happen before normal instruction matching.
