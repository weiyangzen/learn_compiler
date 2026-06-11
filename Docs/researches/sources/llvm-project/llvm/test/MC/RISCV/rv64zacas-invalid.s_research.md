# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64zacas-invalid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zacas-invalid.s`
Negative test for `Zacas` compare-and-swap, focusing on zero-offset-only addressing and the even-register requirement for `amocas.q` destination/source pairs. It is useful because these constraints are architecture-specific and easy to regress in parser/register-class checks.
