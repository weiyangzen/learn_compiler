# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/Hexagon/ELF_hexagon_packet.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/Hexagon/ELF_hexagon_packet.s`
Purpose: packet-oriented Hexagon test mixing extended immediate load, HI16/LO16, and plain call relocations. Important symbols are `main`, `helper`, `hi_insn`, `lo_insn`, `call_insn`, `data1`, and `data2`; integration ensures packet boundaries do not break fixup application.
