# Research: sources/llvm-project/llvm/test/MC/AVR/reloc-directive-err.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/reloc-directive-err.s`
Negative test for `.reloc` with unsupported names `R_INVALID` and `BFD_RELOC_64`. It validates parser diagnostics and that pretty-printed assembly still echoes the directive before failure.
