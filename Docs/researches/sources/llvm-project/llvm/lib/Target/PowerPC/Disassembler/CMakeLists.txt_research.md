# Research: sources/llvm-project/llvm/lib/Target/PowerPC/Disassembler/CMakeLists.txt

Source group: `group-006544-180bf127c878`
Grouped report: `Docs/researches/groups/group-006544-180bf127c878_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/Disassembler/CMakeLists.txt`
- Purpose: builds the `LLVMPowerPCDisassembler` component from `PPCDisassembler.cpp`.
- Important configuration: links `MCDisassembler`, `MC`, `PowerPCInfo`, and `Support`.
- Integration: this is the binary-to-`MCInst` half of the MC toolchain, complementing the asm parser and printer.
- Study notes: the disassembler does not need `PowerPCDesc` here because generated decode tables and info registration are enough.
