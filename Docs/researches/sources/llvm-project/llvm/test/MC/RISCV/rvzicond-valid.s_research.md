# Research: sources/llvm-project/llvm/test/MC/RISCV/rvzicond-valid.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvzicond-valid.s`
Purpose: positive encoding/disassembly for `czero.eqz` and `czero.nez`. Important symbols/config: simple 3-register forms only, checked on RV32/RV64. Dependencies/integration: smoke tests the encoder/decoder for Zicond; risk/study note: minimal but sufficient because the instruction family is tiny.
