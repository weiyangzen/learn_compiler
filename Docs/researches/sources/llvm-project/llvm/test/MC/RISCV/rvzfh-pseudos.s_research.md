# Research: sources/llvm-project/llvm/test/MC/RISCV/rvzfh-pseudos.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvzfh-pseudos.s`
Purpose: tests pseudo-instruction expansion of symbol-based `flh`/`fsh` forms under `+zfhmin` and `+zfbfmin`. Important symbols/config: `flh fa2, a_symbol, a2` and `fsh fa2, a_symbol, a3` must expand to `auipc` plus `%pcrel_lo` access sequences with generated local labels. Dependencies/integration: exercises assembler pseudo expansion and PC-relative relocation syntax; risk/study note: focused on expansion form only, not final relocation objects.
