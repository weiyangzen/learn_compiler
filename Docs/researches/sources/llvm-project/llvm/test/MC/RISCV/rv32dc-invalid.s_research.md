# Research: sources/llvm-project/llvm/test/MC/RISCV/rv32dc-invalid.s

Source group: `group-006937-701c540c9987`
Grouped report: `Docs/researches/groups/group-006937-701c540c9987_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv32dc-invalid.s`
Negative compressed-double test for `+c,+d`, focused on compressed FP register class `FPRC` and compressed 8-byte-aligned offsets for `c.fld*`/`c.fsd*`. Integration role is to prove compressed-FP operand validation before encoding; risk is that these range strings are highly coupled to tablegen/parser implementation details.
