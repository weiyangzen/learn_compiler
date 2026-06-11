# Research: sources/llvm-project/llvm/test/MC/MachO/pending-labels.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/pending-labels.s`
Purpose: checks that relocations against temporary labels resolve to the correct real symbol or section at the same address when emitted later. The `.data` section contains a series of `L*- .` expressions that must map to `_function1`, `_function2`, `__text`, or `__text_cold` in subtractor/unsigned pairs. Study note: this covers delayed/pending label materialization in Mach-O symbol assignment.
