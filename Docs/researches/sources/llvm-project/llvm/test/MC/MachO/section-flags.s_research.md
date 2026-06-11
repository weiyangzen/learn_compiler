# Research: sources/llvm-project/llvm/test/MC/MachO/section-flags.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/section-flags.s`
Purpose: shows that instructions emitted in `.data` mark the section with `SomeInstructions`, while `.text` retains `PureInstructions`. Symbol `f0` is defined in `__data` after `movl $0, %eax`. Integration role: section-flag inference from fragment contents.
