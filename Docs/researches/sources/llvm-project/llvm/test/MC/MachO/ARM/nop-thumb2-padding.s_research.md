# Research: sources/llvm-project/llvm/test/MC/MachO/ARM/nop-thumb2-padding.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/ARM/nop-thumb2-padding.s`
Purpose: verifies Thumb-2 Darwin padding uses `00BF` NOPs. Compared with the ARMv6 test, it locks down the upgrade in padding encoding once Thumb-2 is available. Integration role: protects alignment filler selection.
