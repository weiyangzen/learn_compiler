# Research: sources/llvm-project/llvm/test/MC/Mips/asciiz-directive.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/asciiz-directive.s`
Purpose: checks `.asciiz` behaves exactly like `.asciz` for MIPS. Important symbols/configuration: empty form, single string, multiple strings, and long-string lowering to `.ascii` plus a trailing zero byte. Integration role: confirms canonical assembly printing and directive aliasing; risk is target-specific divergence from `.asciz`.
