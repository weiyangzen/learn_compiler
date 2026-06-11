# Research: sources/llvm-project/llvm/test/MC/RISCV/rvzfhmin-invalid.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvzfhmin-invalid.s`
Purpose: negative coverage for `+zfhmin`. Important symbols/config: simm12 range errors, malformed memory syntax, bad register classes for `fmv.x.h`/`fmv.h.x`, and explicit rejection of full `Zfh` instruction `fmadd.h`. Dependencies/integration: tests parser diagnostics and extension gating wording; risk/study note: useful for separating `zfhmin` from `zfh`.
