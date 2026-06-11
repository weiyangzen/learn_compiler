# Research: sources/llvm-project/llvm/test/MC/AVR/inst-or.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/inst-or.s`
Two-register `or` coverage with swapped operand orders and high registers. Useful study note: AVR binary register ops reuse common bit layouts, so this guards the generic encoder path.
