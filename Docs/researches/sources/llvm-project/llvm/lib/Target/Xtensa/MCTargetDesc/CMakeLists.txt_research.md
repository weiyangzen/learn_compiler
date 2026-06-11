# Research: sources/llvm-project/llvm/lib/Target/Xtensa/MCTargetDesc/CMakeLists.txt

Source group: `group-006637-3203cf84a21b`
Grouped report: `Docs/researches/groups/group-006637-3203cf84a21b_research.md`

## `sources/llvm-project/llvm/lib/Target/Xtensa/MCTargetDesc/CMakeLists.txt`
Build definition for Xtensa’s MC target-description library. It groups the asm backend, ELF writer, inst printer, asm info, code emitter, target-desc registration, and target streamer into `LLVMXtensaDesc`, linked against `MC`, `Support`, and `XtensaInfo`. Study note: this library is the shared MC substrate used by parser, disassembler, assembler, and object emission.
