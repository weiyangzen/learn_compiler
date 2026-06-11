# Research: sources/llvm-project/llvm/test/MC/RISCV/smctr-ssctr-valid.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/smctr-ssctr-valid.s`
Purpose: checks `sctrclr` for either `+smctr` or `+ssctr`. Important config: positive runs for both extensions on RV32/RV64 and negative runs without either extension. Dependencies/integration: validates feature aliasing where one mnemonic is shared by machine- and supervisor-level variants; risk/study note: single-instruction extension gate test.
