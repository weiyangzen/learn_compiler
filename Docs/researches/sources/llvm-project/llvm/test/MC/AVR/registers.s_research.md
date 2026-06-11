# Research: sources/llvm-project/llvm/test/MC/AVR/registers.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/registers.s`
Tests register aliases `xl/xh/yl/yh/zl/zh`, including uppercase `XL`, and confirms canonical disassembly back to `r26..r31`. Integration role is alias parsing/case-insensitivity for AVR special registers.
