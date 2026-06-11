# Research: sources/llvm-project/llvm/lib/Target/M68k/MCTargetDesc/M68kMCCodeEmitter.cpp

Source group: `group-006527-57b10bcf341c`
Grouped report: `Docs/researches/groups/group-006527-57b10bcf341c_research.md`

## `sources/llvm-project/llvm/lib/Target/M68k/MCTargetDesc/M68kMCCodeEmitter.cpp`
Encodes `MCInst` into big-endian machine code and fixups. Important pieces are templated `encodeRelocImm`/`encodePCRelImm` with word-swapping for split 32-bit immediates, `encodeFPSYSSelect`, `encodeInverseMoveMask`, `getMachineOpValue`, and `encodeInstruction` writing 16-bit chunks from generated `getBinaryCodeForInstr`. This is the critical ABI/binary-emission layer; risks are nuanced PC-relative offset handling for sub-word fields, dependence on generated emitter tables, and fatal rejection of unsupported expressions outside relocatable/immediate contexts.
