# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-movbe.s

Source group: `group-007141-ccfae7dda1d0`
Grouped report: `Docs/researches/groups/group-007141-ccfae7dda1d0_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-movbe.s`
Tests endian-swapping `movbe` loads and stores for 16/32/64-bit widths. The interesting configuration is that store forms are more expensive and use store ports, while load forms keep ordinary load-port pressure; 64-bit store is the heaviest sampled case. Study note: width materially changes uOp count here, unlike plain mov-like instructions.
