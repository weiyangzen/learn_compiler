# Research: sources/llvm-project/llvm/test/MC/ARM/armv8.2a-dotprod-t32.s

Source group: `group-006903-a84790245c15`
Grouped report: `Docs/researches/groups/group-006903-a84790245c15_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/armv8.2a-dotprod-t32.s`
Purpose: Thumb/T32 companion to the A32 dot-product test. Important config: same instruction families and CPU aliases, but `-triple thumb`; integration role: confirms feature gating and byte order for T32 encodings; study note: compare with the A32 file to see how the same semantic instruction is serialized differently in T32.
