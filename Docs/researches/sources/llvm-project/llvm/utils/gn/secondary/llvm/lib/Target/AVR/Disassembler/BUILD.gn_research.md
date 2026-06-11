# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/AVR/Disassembler/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/AVR/Disassembler/BUILD.gn`
Purpose: builds `LLVMAVRDisassembler`. Key symbols: `AVRGenDisassemblerTables`, `AVRDisassembler.cpp`. Dependencies: CodeGen, MCDisassembler, Support, AVR codegen/desc/info. Integration: target disassembly. Risks/study: depends on full `LLVMAVRCodeGen`, not just descriptor libs, which is atypical and worth checking.
