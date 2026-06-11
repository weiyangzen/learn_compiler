# Research: sources/llvm-project/llvm/test/MC/AArch64/seh-packed-epilog.s

Source group: `group-006754-1bb56b82b8cf`
Grouped report: `Docs/researches/groups/group-006754-1bb56b82b8cf_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/seh-packed-epilog.s`
Purpose: checks when epilogues can be packed/shared against prologue opcodes and when they cannot.
Important symbols/configuration: functions `func`, `packed2`, `nonpacked1`, `nonshared2`, `nonshared3`; verifies `EpiloguePacked` and `EpilogueOffset`.
Dependencies/integration: targets the heuristics that detect canonical reverse-epilogue structure and opcode sharing in `.xdata`.
Risks/study notes: the distinction between “packed” and “shared with prologue opcodes” is the point; mismatches at a single opcode disable sharing.
