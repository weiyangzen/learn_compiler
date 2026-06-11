# Research: sources/llvm-project/llvm/test/MC/RISCV/rv32zilsd-pseudos.s

Source group: `group-006937-701c540c9987`
Grouped report: `Docs/researches/groups/group-006937-701c540c9987_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv32zilsd-pseudos.s`
Pseudo-expansion test showing symbol-addressed `ld` and `sd` lower into `auipc` + `%pcrel_lo` forms with generated local labels. Integration role is relocation/lowering coverage rather than direct encoding checks.
