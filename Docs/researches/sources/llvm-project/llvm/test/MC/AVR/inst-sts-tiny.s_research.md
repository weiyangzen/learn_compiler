# Research: sources/llvm-project/llvm/test/MC/AVR/inst-sts-tiny.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/inst-sts-tiny.s`
Compact `sts` test for `-mattr=sram,tinyencoding`, with numeric and symbolic expressions. Key integration detail is `R_AVR_LDS_STS_16`; the odd-looking `sts x, r25` / `sts r25+1, r25` cases confirm expression parsing goes through fixups, not register syntax.
