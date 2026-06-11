# Research: sources/llvm-project/llvm/test/MC/RISCV/rv32fc-aliases-valid.s

Source group: `group-006937-701c540c9987`
Grouped report: `Docs/researches/groups/group-006937-701c540c9987_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv32fc-aliases-valid.s`
Alias-expansion test for compressed single-precision FP load/store forms with omitted zero offsets and raw numeric register spellings. It verifies canonical no-alias output for `c.flw`, `c.fsw`, `c.flwsp`, and `c.fswsp`; useful note is that the file is about parser sugar rather than encoding boundaries.
