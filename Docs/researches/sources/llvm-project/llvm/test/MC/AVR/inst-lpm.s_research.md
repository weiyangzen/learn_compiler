# Research: sources/llvm-project/llvm/test/MC/AVR/inst-lpm.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/inst-lpm.s`
Tests both bare `lpm` and register forms `lpm Rd, Z/Z+` when `-mattr=lpm,lpmx` is present. This exercises optional instruction-set extensions and special default-no-operand syntax; risk is operand-form selection during parsing.
