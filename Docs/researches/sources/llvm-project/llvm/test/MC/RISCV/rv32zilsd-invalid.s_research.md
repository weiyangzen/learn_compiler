# Research: sources/llvm-project/llvm/test/MC/RISCV/rv32zilsd-invalid.s

Source group: `group-006937-701c540c9987`
Grouped report: `Docs/researches/groups/group-006937-701c540c9987_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv32zilsd-invalid.s`
Negative `zilsd` test for signed 12-bit offset ranges and even-register requirements on `ld/sd`. The interesting visible detail is that operand-shape errors on odd registers are surfaced directly as “register must be even.”
