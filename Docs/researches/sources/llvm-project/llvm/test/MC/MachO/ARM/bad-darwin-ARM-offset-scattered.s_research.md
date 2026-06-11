# Research: sources/llvm-project/llvm/test/MC/MachO/ARM/bad-darwin-ARM-offset-scattered.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/ARM/bad-darwin-ARM-offset-scattered.s`
Purpose: negative test for oversized scattered relocation offsets on 32-bit ARM Darwin. The large `.space` creates an offset `0x1029EB8`, and `movw r0, :lower16:(fn2-L1)` must fail because Mach-O cannot encode that displacement in the resulting scattered relocation. Study note: this is about object-format limits, not ARM instruction legality.
