# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64i-pseudos.s

Source group: `group-006937-701c540c9987`
Grouped report: `Docs/researches/groups/group-006937-701c540c9987_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64i-pseudos.s`
Pseudo-expansion test showing symbol-addressed `lwu`, `ld`, and `sd` lower into `auipc` plus `%pcrel_lo` sequences with generated labels. It is relocation-lowering coverage rather than raw instruction testing.
