# Research: sources/llvm-project/llvm/test/MC/AVR/inst-sbiw.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/inst-sbiw.s`
Tests `sbiw` under `-mattr=addsubiw` with register aliases (`X`, `Z`), raw numeric pairs, and symbolic 6-bit immediates. Key relocation is `R_AVR_6_ADIW`; risk is pair normalization and symbolic truncation into the limited immediate field.
