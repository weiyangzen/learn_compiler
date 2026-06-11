# Research: sources/llvm-project/llvm/test/MC/RISCV/rvzihintntlc-invalid.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvzihintntlc-invalid.s`
Purpose: negative syntax tests for compressed `c.ntl.*` forms. Important config: no operands allowed; these tests assume `+zihintntl,+c` during parsing. Dependencies/integration: parser-shape coverage for compressed hint mnemonics; risk/study note: extension availability is not the focus here.
