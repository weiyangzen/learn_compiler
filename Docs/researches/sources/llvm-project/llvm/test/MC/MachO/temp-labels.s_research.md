# Research: sources/llvm-project/llvm/test/MC/MachO/temp-labels.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/temp-labels.s`
Purpose: checks `-save-temp-labels` preserves temporary label `L0` in the symbol table. Important symbols/configuration: `_f0` at offset `0`, `L0` at offset `4`, both in `__text`. Integration role: validates assembler option plumbing into Mach-O symbol emission; risk is dropping temporary labels or mis-valuing their addresses.
