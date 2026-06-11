# Research: sources/llvm-project/llvm/test/MC/AVR/inst-cbr.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/inst-cbr.s`
Purpose: checks `cbr` is assembled as canonical `andi` with complemented immediate. Important coverage is printer normalization: input `cbr` disassembles as `andi` with the effective mask. Integration role is alias lowering behavior.
