# Research: sources/llvm-project/llvm/test/MC/ARM/inst-thumb-suffixes-auto.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/inst-thumb-suffixes-auto.s`
Purpose: verifies plain `.inst` in Thumb assembly auto-selects `.inst.n` or `.inst.w` based on operand size. Important example is `.inst 0x4770, 0xf04f002a` expected to print as one narrow and one wide directive. Integration role is convenience parsing/printing for Thumb raw instruction data; risk is ambiguity resolution regressions.
