# Research: sources/llvm-project/llvm/test/MC/RISCV/rvzicboz-valid.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvzicboz-valid.s`
Purpose: positive encoding/disassembly for `cbo.zero`. Important config: `(t0)` and `0(t0)` are equivalent encodings across RV32/RV64. Integration role: minimal smoke test for the zeroing subextension; risk/study note: single-instruction scope.
