# Research: sources/llvm-project/llvm/test/MC/RISCV/zibi-invalid.s

Source group: `group-006943-74769fb4e9bb`
Grouped report: `Docs/researches/groups/group-006943-74769fb4e9bb_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/zibi-invalid.s`
Purpose: negative diagnostics for experimental `Zibi` branch-with-immediate instructions `beqi` and `bnei`. It checks two operand classes separately: compare immediates must be non-zero and in `[-1, 31]`, and branch offsets must be 2-byte aligned and in `[-4096, 4094]`; integration role is parser/validator coverage for `+experimental-zibi`; risk is tight coupling to exact diagnostic text and operand-column locations.
