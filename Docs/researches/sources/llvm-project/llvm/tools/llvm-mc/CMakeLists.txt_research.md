# Research: sources/llvm-project/llvm/tools/llvm-mc/CMakeLists.txt

Source group: `group-007205-f658d4158197`
Grouped report: `Docs/researches/groups/group-007205-f658d4158197_research.md`

## `sources/llvm-project/llvm/tools/llvm-mc/CMakeLists.txt`
- Purpose: build recipe for `llvm-mc`.
- Important symbols/config: links asm parsers, descs, disassemblers, infos, `MC`, `MCParser`, `Support`, `TargetParser`, `DWARFCFIChecker`; sources are `llvm-mc.cpp` and `Disassembler.cpp`.
- Dependencies: DWARF CFI checker support is explicitly linked for `-validate-cfi`.
- Integration role: builds the general-purpose MC playground/assembler/disassembler utility.
- Risks: output-mode features rely on wide target support and MC streamer combinations.
- Study notes: the separate `Disassembler.cpp` is a text-hex disassembly helper used by several action modes.
