# Research: sources/llvm-project/llvm/test/MC/AVR/inst-lds-tiny.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/inst-lds-tiny.s`
Tests the compact `lds` form enabled by `-mattr=sram,tinyencoding`, including numeric addresses and symbolic/register-like expressions. Important dependency is relocation kind `R_AVR_LDS_STS_16`; risk is that syntactically odd expressions like `r21` or `z+6` are treated as relocatable addresses, not register/addressing-mode syntax.
