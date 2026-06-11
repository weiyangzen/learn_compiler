# Research: sources/llvm-project/llvm/test/MC/MachO/ARM/thumb-bl-jbits.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/ARM/thumb-bl-jbits.s`
Purpose: regression test for correct Thumb `bl` J1/J2 bit encoding on a large backward branch assembled from a label reference. The huge data gap forces a displacement of `-4441096`, and the section bytes are checked directly. Risk: branch immediate recomposition bugs are subtle and architecture-specific.
