# Research: sources/llvm-project/llvm/test/MC/MachO/ARM/relax-thumb-ldr-literal.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/ARM/relax-thumb-ldr-literal.s`
Purpose: checks that `ldr r2, (_foo - 4)` is relaxed to a direct function-relative literal form with no relocation. Important outcome is the exact section bytes `5FF80820` and zero relocations. Risk: expression handling or relaxation changes could reintroduce relocations or misencode offsets.
