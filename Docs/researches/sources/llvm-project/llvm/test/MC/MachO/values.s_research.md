# Research: sources/llvm-project/llvm/test/MC/MachO/values.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/values.s`
Purpose: checks symbol values for internal/external definitions across `__text` and `__data` on 32-bit Mach-O. Important symbols/configuration: `text_def_int`, `text_def_ext`, `data_def_int`, `data_def_ext`, with expected offsets `0x4/0x8/0x10/0x14`. Integration role: basic symbol-table correctness coverage; risk is value miscalculation when switching sections or setting `.globl`.
