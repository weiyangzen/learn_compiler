# Research: sources/llvm-project/llvm/test/MC/MachO/ARM/nop-armv6t2-padding.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/ARM/nop-armv6t2-padding.s`
Purpose: same padding check for ARMv6T2, where `.align` should use the newer architectural NOP encoding (`E320F000`). This distinguishes per-CPU padding selection logic. Risk: generic padding changes can accidentally erase CPU-specific behavior.
