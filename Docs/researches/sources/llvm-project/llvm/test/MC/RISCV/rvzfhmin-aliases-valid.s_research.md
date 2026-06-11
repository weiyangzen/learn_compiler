# Research: sources/llvm-project/llvm/test/MC/RISCV/rvzfhmin-aliases-valid.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvzfhmin-aliases-valid.s`
Purpose: alias smoke test for minimal half-precision extension `+zfhmin`. Important config: only `flh`/`fsh` aliases are present, checked under alias/no-alias modes and object round-trip. Integration role: distinguishes minimal extension behavior from full `zfh`; risk/study note: intentionally narrow.
