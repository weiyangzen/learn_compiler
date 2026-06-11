# Research: sources/llvm-project/llvm/lib/Target/VE/MCTargetDesc/CMakeLists.txt

Source group: `group-006598-69e90d4573a8`
Grouped report: `Docs/researches/groups/group-006598-69e90d4573a8_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/MCTargetDesc/CMakeLists.txt`
- Purpose: builds the VE MC target-description library.
- Important symbols/config: sources include assembler backend, ELF writer, inst printer, asm info, code emitter, target desc, and target streamer; links `CodeGenTypes`, `MC`, `Support`, `TargetParser`, `VEInfo`.
- Dependencies/integration: this is the core MC layer used by parser, disassembler, assembler, and object emission.
- Risks: broad dependency hub; mistakes here break most VE tooling paths.
- Study notes: use as the entry point for VE ABI/object-format tooling.
