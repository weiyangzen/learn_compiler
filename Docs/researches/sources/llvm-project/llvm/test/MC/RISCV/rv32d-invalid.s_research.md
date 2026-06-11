# Research: sources/llvm-project/llvm/test/MC/RISCV/rv32d-invalid.s

Source group: `group-006937-701c540c9987`
Grouped report: `Docs/researches/groups/group-006937-701c540c9987_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv32d-invalid.s`
Negative RV32D test covering double-precision load/store offset range, malformed memory syntax, bad FP/int register placement, and invalid FP register names. It exists to pin assembler diagnostics for the `D` extension; fragile points are exact wording for `%lo/%pcrel_lo/%tprel_lo`-style operand expectations.
