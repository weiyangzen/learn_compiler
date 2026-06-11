# Research: sources/llvm-project/llvm/test/MC/ARM/mode-switch.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/mode-switch.s`
Purpose: tests `.code 16` / `.code 32` and `.thumb` / `.arm` mode switching within one source stream. Important symbols are `add.w`, `add`, and `adds`, each expected to encode according to the current mode after switches. Integration role is assembler state management for ISA mode changes; low risk but central to mixed-mode assembly correctness.
