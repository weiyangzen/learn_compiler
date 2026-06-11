# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64p-invalid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64p-invalid.s`
Negative parser/validator coverage for experimental `P` on RV64. It concentrates on immediate ranges, RV32-only instruction rejection, and malformed/unsupported mnemonics like `pli.dh`; the visible FIXME shows one diagnostic is known-wrong (`invalid operand` instead of requiring RV32I), so this file documents both current constraints and an existing error-reporting gap.
