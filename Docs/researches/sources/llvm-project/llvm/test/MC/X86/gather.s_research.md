# Research: sources/llvm-project/llvm/test/MC/X86/gather.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/gather.s`
Purpose: check assembler warnings for illegal-but-encodable register overlap in gather instructions. Important symbols/config: `vgatherdps`, `vpgatherdd`, `vpgatherqd`, `vpgatherdq`, with destination/mask/index aliases causing warnings on stderr. Integration role: tests diagnostic quality without rejecting codegen; risk/study note: a good reminder that MC sometimes emits bytes while still warning about architectural constraints.
